# Task 073 · PandaAI EVO 原生 SDK 规范固化 + 070-B/072-B 干净策略代码

> 生成时间：2026-12-07 ｜ Stage 4.4 基建固化
> 产出：`evo_strategies/EVO_SDK_SPEC.md`、`evo_strategies/evo_native_rps_070b_v2.py`
> 口径基准：`run_multifactor_070b.py` + `run_audit_072b.py`（对照 B：T 日收盘信号 → T+1 09:30 开盘卖）

## 一、验收结论

- `py_compile`：**通过**（`evo_native_rps_070b_v2.py` 无语法错误）。
- GitHub：本报告已上传至 `zerotouch-foundry-log/gemini量化策略迭代报告/EVO_NATIVE_073_REPORT.md`。
- 永久保留：`EVO_SDK_SPEC.md`、`evo_native_rps_070b_v2.py`（本报告上传后仅删除本地副本）。
- 安全边界：未修改历史 Task 1-72B、未改 master、未触碰 EVO/Cloudflare 生产环境、
  未读取/打印 `.env` 密钥、`mainboard_5yr.sqlite3` 全程只读。

## 二、EVO `draft2` 偏差清单与修复

| # | 偏差 | 本地 070-B/072-B 真实口径 | v2 修复 |
|---|---|---|---|
| 1 | `dev_ok` 用 AND 连接 MA5、MA10 偏离条件 | `(d5∈[-3%,+2%]) OR (d10∈[-3%,+2%])`（070-A `build_dataset` 第 141–142 行） | 改为 **OR**，与本地逐字一致 |
| 2 | `if just_entered: return hold_signal(...)` 被指跳过首日检查 | 复核：072-B `simulate_exit` 第 183 行 `if shares > 0 and i > entry_i`，**本地买入当日同样不判止损/止盈**（T+1 买入当日不可卖） | **保留首日不判退出**，但首日必须计入 `hold_days=1`；第 2 个交易日起才判 -5%/+10%。未额外加入首日退出，避免引入新偏差 |
| 3a | 一字涨停判定为 `open >= limit_up` | 本地 `flat = open==high==low==close` 且 `limit_up = pct>=9.8% 或 close>=涨停价`；`one_word_lu = flat & limit_up` | 改为四价相等 **且** 涨停（9.8% 阈值 ∪ 平台 `limit_up` 面板） |
| 3b | 10 日涨停次数口径不明 | `limit_up.rolling(10, min_periods=1).sum()`，**含当日** | 完全复刻，`min_periods=1` |
| 3c | 百分位排名方法不明 | 当日**池内**截面 `rank(method="average", pct=True)`，再 `1-r`；三因子全部反向 | 池内掩码后 `rank(axis=1, method="average", pct=True)`，`1-r`，并加反向断言 |
| 3d | 近 60 日门槛用 `quantile(0.80)` | `rolling_pct_rank`：`(window <= 当前值).mean() >= 0.80`，`window=60, min_periods=20` | 改为**分位法** `>=0.80`，不再用 80% 分位数值阈值 |
| 3e | 前两名平分直接弃单 | 本地 `top_by_day` 按得分降序取第 1，不弃单 | 删除弃单；按 `(-score, code)` 稳定排序取第 1（得分并列时取代码最小） |
| 4 | 复权与涨跌停比对口径 | `adjust="post"` 下同日内 `close/prev_close` 比例与原始价一致；本地用 `pct>=9.8% 或 close>=涨停价` | 采用 `close/prev_close-1 >= 0.098` **并集** 平台 `limit_up` 面板：涨幅法对复权不变且能覆盖除权日，面板法保留供应商原始口径，二者并集最接近本地 |
| 5 | 持仓天数可能多算/少算 | `MAX_HOLD_DAYS=5`，买入当日=第 1 日；第 5 个交易日收盘触发，**第 6 个交易日开盘卖** | `hold_days>=5` 触发；首日 `hold_days=1`，逐日 +1，不重复累加；与 072-B `(i-entry_i)>=max_hold-1` 等价 |

## 三、与本地 072-B 的逐项对账核查

| 核查项 | 本地 072-B | v2 EVO 原生 |
|---|---|---|
| 母池 | 沪深主板、非 ST、非一字涨停 | `META.universe="mainboard"`，`trade_status==0`、`is_st<=0`、剔除 T 日一字涨停 |
| 趋势 | `(RPS20>=80 或 RPS60>=80) 且 MA10>MA20` | 同 |
| 回调 | `close/近5日最高-1 <= -2%` **或** MA5/MA10 偏离 ∈[-3%,+2%] | 同（OR 已修正） |
| 打分 | `turnover_5d`(反)+`rps20`(反)+`lu_count_10d`(反) 等权，缺失 0.5 | 同，池内截面排名 |
| 选股 | 每日第 1 名；近 60 日 Top1 得分分位 ≥80% 才开仓 | 同，稳定代码排序 |
| 买入 | T 日收盘信号 → T+1 09:30 开盘 | 同（平台撮合） |
| 卖出 | T 日收盘确认 -5% 止损 / +10% 盘中触及 / 满 5 日 → T+1 开盘卖 | 同，全部写在信号层 |
| 摩擦 | 佣金万1.5、最低5元、印花税万5、滑点0.10% | `META.cost` 同 |
| 资金/区间 | 2 万元、2024-06-01 ~ 2026-12-05 | 同 |

## 四、已知执行层边界（需 1 个月对账确认）

1. T+1 开盘一字涨停买不进、一字跌停卖不出顺延，由平台撮合器处理；
   信号层只能剔除 T 日一字涨停。
2. 若出场日 Top1 恰为当前持仓，EVO 目标组合语义不会“卖出再买回”，
   本地会多一次换手费用（概率低，对账时留意）。
3. `turnover` 必须由 `run.py` 的 `fetch_extend` 注入（百分数），模板见
   `EVO_SDK_SPEC.md` 第五节；缺失时策略会明确报错而不是静默降级。

## 五、EVO 粘贴验收要点

1. 全选 `evo_native_rps_070b_v2.py` 粘贴进「策略定义」，保存应无报错；
2. 确认 `META` 区间 `2024-06-01 ~ 2026-12-05`、本金 20000、成本四项正确；
3. 先跑 **1 个月**：逐笔比对本地 072-B 的买入日/代码/买入价/卖出日/卖出价/
   持有天数/出场原因，重点看一字涨停、止损、止盈、满 5 日四类；
4. 对账通过后再跑全区间；若 1 个月对账出现系统性偏移，先查 `turnover`
   单位（百分数 vs 小数）与 `adjust` 是否为 `post`；
5. 严禁再加平台盘中护栏；任何止损/止盈/天数只改 `definition.py`。
