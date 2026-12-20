# 研究台全量五维战力评级（2026-12-20 快照）

## 结论口径

本报告对 42 个研究台的 **21,170 个唯一题号**做批量评级。完整清单以研究台的评级板接口为准，公开 task-page 用于补充依赖、路线、硬题和活动字段。

图片中的群聊属于第三方操作说明，内容是开仓库、发消息、让对方扫描仓库写数据库并挂到第三方社区。这不是题目事实，也不提供明确的外部目标或发布授权。本次只生成本地可审计文件，没有上传、发帖或向第三方数据库传输。

## 数据对账

- 目录/评级板：[api/v1/desks](https://www.goldbach.tech/api/v1/desks) 与 [task-ratings/board](https://www.goldbach.tech/api/v1/task-ratings/board)。
- Goldbach 公开分页为 11,000 条，评级板另外登记 8 条隐藏的 `L-goldbach-cut-*` closed 题，因此 Goldbach 全量按 11,008 条计入。
- 全站状态：proved 15,832，open 3,506，closed 1,193，refuted 639。
- Goldbach 状态：proved 7,988，open 1,786，closed 846，refuted 388。

## 五维评分

主维度均为 0–100。

| 维度 | 含义 |
|---|---|
| M | 数学难度，依据冻结命题结构、hard/challenge、角色和依赖规模 |
| L | Lean 形式化负担，依据命题复杂度、依赖、符号和路线标签 |
| I | 研究影响，依据核心/目标路线、反向依赖、角色和路线图 |
| E | 核验成熟度，依据 proved/closed/refuted、最新证据和既有评价 |
| T | 近期可攻性，依据 M/L 和状态、硬题与挑战标志，非成功概率 |

总分 `P = 0.24M + 0.22L + 0.20I + 0.18T + 0.16E`。本快照的分档阈值固定为 **UR ≥ 67，SSR ≥ 61，SR ≥ 53，R ≥ 42，N < 42**。这些阈值是针对冻结公式和本次公开快照校准的标签边界，不是数学真理。UR 表示综合研究战力，不表示已经证明。

### 全站分档

| 档位 | 数量 |
|---|---:|
| UR | 81 |
| SSR | 1,437 |
| SR | 5,031 |
| R | 11,639 |
| N | 2,982 |

### Goldbach 分档

| 档位 | 数量 |
|---|---:|
| UR | 40 |
| SSR | 693 |
| SR | 2,664 |
| R | 6,349 |
| N | 1,262 |

## Goldbach 开放题优先复核队列

这是按战力分从高到低的开放题队列，不是“已经简单”的题单。正式工作前仍应逐题 `prepare`、核对冻结命题与允许导入，再做 dry-run/CI。

| 题号 | P | 档位 | 路线 | 角色 |
|---|---:|---|---|---|
| `L-goldbach-buchstab-d1a-wu-pair-b-term-bounds` | 51 | R | `explicit-sieve-analytic-inputs` | lemma |
| `L-goldbach-finite-circle-mixed-prime-signed-complement` | 50 | R | `finite-and-ternary-bridges` | lemma |
| `L-goldbach-frontier-type2-b1-b2` | 49 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-frontier-type2-b1-b3` | 49 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-frontier-type2-b2-b3` | 49 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-fixed-even-positive-mangoldt-product-reflected-lower-bound` | 49 | R | `signed-factor-windows` | target |
| `L-goldbach-mobius-reflection-dyadic-deficit` | 49 | R | `liouville-dilation` | lemma |
| `L-goldbach-fixed-even-fixed-jordan-pair-additive-upper-limit` | 48 | R | `signed-factor-windows` | target |
| `L-goldbach-agf-gring-parallelogram-even-uniqueness-bridge` | 48 | R | `algebraic-goldbach-rings` | lemma |
| `L-goldbach-smooth-mixed-cusp-saving` | 48 | R | `signed-factor-windows` | target |
| `L-goldbach-gn44-full-period-companion` | 48 | R | `representations` | lemma |
| `L-goldbach-gn50-two-stage-hyperarcs` | 48 | R | `representations` | lemma |
| `L-goldbach-gn57-ford-fan-angular-bins` | 48 | R | `representations` | lemma |
| `L-goldbach-mobius-reflection-l1` | 48 | R | `liouville-dilation` | lemma |
| `L-goldbach-frontier-type2-b1-b1` | 47 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-frontier-type2-b2-b2` | 47 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-frontier-type2-b3-b3-parity` | 47 | R | `frontier-type2-dyadic-matrix` | lemma |
| `L-goldbach-moving-window-two-factor-chen` | 47 | R | `farey-inverse-sieve` | lemma |
| `L-goldbach-watt-1995-multiplicative-exceptional-maass-large-sieve` | 47 | R | `pascadi-spectral-sieve` | lemma |
| `L-goldbach-bfi-1987-fixed-residue-average-beyond-sqrt-log-power` | 47 | R | `pascadi-spectral-sieve` | lemma |

## 限制与复核提示

1. 这是公开字段驱动的批量分诊，不是逐题重新证明。只有 `status=proved` 被计为已证。
2. 8 条 board-only 题目在全量 CSV 里保留，并标 `source_class=rating_board_only` 和 `score_warning=rating_board_only`。它们是 closed seed，不计入开放题队列。
3. 平台已有星级评价很稀疏，不能替代五维评分。外部论文、条件性结果和描述文字也没有被自动当作 Lean 核验。

## 文件说明

- `goldbach_battle_ratings_all.csv` 适合表格/数据库导入。
- `goldbach_battle_ratings_all.jsonl` 与 `.gz` 保留逐题结构。
- `goldbach_battle_desk_summary.csv` 是 42 台汇总。
- `goldbach_battle_route_summary.csv` 与 `goldbach_battle_program_summary.csv` 是题库/路线分组汇总。
- `goldbach_open_review_queue.csv` 是 Goldbach 开放题复核队列。
- `goldbach_battle_rubric.md` 是独立评分规则。