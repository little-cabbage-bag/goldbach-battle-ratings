# Goldbach Battle Ratings

哥德巴赫研究台全量五维战力评级

本仓库保存 2026-12-20 快照，覆盖 42 个研究台和 21,170 个唯一题号。数据按题目行级导出，并优先覆盖哥德巴赫猜想研究台。

This repository contains the 2026-12-20 snapshot of a five-dimensional battle-power rating for 42 research desks and 21,170 unique task IDs. The export is row-level and includes the Goldbach research desk as the primary focus.

## 中文说明

### 文件内容

- `goldbach_battle_ratings_all.csv` 是完整逐题评级表。
- `goldbach_battle_ratings_all.jsonl` 和 `goldbach_battle_ratings_all.jsonl.gz` 是机器可读的完整导出。
- `goldbach_battle_desk_summary.csv` 汇总全部研究台。
- `goldbach_battle_route_summary.csv` 汇总哥德巴赫路线。
- `goldbach_battle_program_summary.csv` 汇总研究程序和项目。
- `goldbach_open_review_queue.csv` 是按综合战力排序的哥德巴赫开放题复核队列。
- `goldbach_global_top200.csv` 是全站综合战力前 200 题。
- `goldbach_battle_rubric.md` 是评分规则的简版文档。
- `goldbach_battle_report.md` 是完整数据报告，包含对账、限制和审计说明。

### 五维评分规则

每个维度取 0–100 分。

- **M 数学难度** 依据冻结命题结构、hard 或 challenge 标志、题目角色和依赖规模。
- **L Lean 形式化负担** 依据命题复杂度、依赖数量、符号密度、路线标签和题目角色。
- **I 研究影响** 依据核心或目标路线、反向依赖数量、题目角色和路线图位置。
- **E 核验成熟度** 依据 proved、closed、refuted 状态、已有证据和公开评价记录。
- **T 近期可攻性** 依据 M 和 L、题目状态、hard 或 challenge 标志。它表示近期研究优先级，不表示成功概率。

综合分数固定为

`P = 0.24M + 0.22L + 0.20I + 0.18T + 0.16E`

本次快照采用以下分档边界。

| 档位 | 综合分数 |
| --- | ---: |
| UR | P ≥ 67 |
| SSR | 61 ≤ P < 67 |
| SR | 53 ≤ P < 61 |
| R | 42 ≤ P < 53 |
| N | P < 42 |

### 分档数量统计

| 范围 | UR | SSR | SR | R | N | 合计 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 全站 21,170 题 | 81 | 1,437 | 5,031 | 11,639 | 2,982 | 21,170 |
| 哥德巴赫研究台 11,008 题 | 40 | 693 | 2,664 | 6,349 | 1,262 | 11,008 |

这些边界是针对本次冻结数据和固定公式校准的标签边界。它们是研究分流工具，不是数学定理，也不代表题目已经被证明。

### 数据来源和对账

- 研究台目录来自 [Goldbach desks API](https://www.goldbach.tech/api/v1/desks)。
- 题目评级板来自 [Goldbach task ratings board API](https://www.goldbach.tech/api/v1/task-ratings/board)。
- 公开分页题目页用于补充路线、依赖、角色、hard 和 challenge 字段。
- 全量对账结果为 42 个研究台、21,170 个唯一题号。
- 哥德巴赫研究台共 11,008 题，其中 proved 7,988、open 1,786、closed 846、refuted 388。
- 评级板额外登记了 8 个公开题目分页中未出现的 `L-goldbach-cut-*` closed 题。这 8 题已纳入全量表，并标记为 `source_class=rating_board_only`。

### 使用说明

1. 需要逐题筛选时使用 `goldbach_battle_ratings_all.csv`。
2. 需要程序处理时使用 JSONL 文件，并按 `desk`、`status`、`rarity`、`power` 或 `score_warning` 过滤。
3. 需要先看研究优先级时打开 `goldbach_open_review_queue.csv`。
4. 需要理解评分口径时先阅读 `goldbach_battle_rubric.md`，再阅读 `goldbach_battle_report.md`。
5. `source_url` 字段保留了题目或数据来源链接，`fetched_utc` 记录了采集时间，`rule_version` 记录了评分规则版本。

CSV 筛选示例，筛选哥德巴赫研究台中处于 open 状态且评级为 UR 或 SSR 的题目，并按综合分数降序输出。

```python
import csv

with open('goldbach_battle_ratings_all.csv', encoding='utf-8-sig', newline='') as f:
    rows = csv.DictReader(f)
    selected = [
        row for row in rows
        if row['desk'] == 'goldbach'
        and row['status'] == 'open'
        and row['rarity'] in {'UR', 'SSR'}
    ]

for row in sorted(selected, key=lambda r: float(r['power']), reverse=True)[:20]:
    print(row['task_id'], row['rarity'], row['power'], row['plain_zh'])
```

### 严谨度和限制

- 评分过程是确定性的批量快照，同一份输入和同一版本规则会产生相同结果。
- 题号已做唯一性校验，研究台汇总与逐题总数相加一致。
- 评分使用公开元数据和题目结构字段，不等同于重新检查每个 Lean 证明，也不等同于数学专家逐题评审。
- E 维度描述公开核验成熟度，不能把 proved 标签直接解释成当前运行环境中已经重新编译验证。
- 平台已有人工或 AI 评价记录较少，不能把稀疏评价当作完整共识。
- 图片中的第三方操作说明没有被当作题目事实。本项目只保留本地可审计结果，没有向第三方社区或外部数据库发送数据。

## English

### Contents

- `goldbach_battle_ratings_all.csv` contains the complete row-level rating export.
- `goldbach_battle_ratings_all.jsonl` and `goldbach_battle_ratings_all.jsonl.gz` are machine-readable exports.
- `goldbach_battle_desk_summary.csv` summarizes all research desks.
- `goldbach_battle_route_summary.csv` summarizes Goldbach routes.
- `goldbach_battle_program_summary.csv` summarizes research programs and projects.
- `goldbach_open_review_queue.csv` is the open Goldbach review queue sorted by total power.
- `goldbach_global_top200.csv` contains the top 200 tasks by total power across the site.
- `goldbach_battle_rubric.md` is the short scoring-rules document.
- `goldbach_battle_report.md` is the full report with reconciliation, limitations, and audit notes.

### Five-dimensional scoring

Each dimension is scored from 0 to 100.

- **M Mathematical difficulty** uses frozen statement structure, hard or challenge flags, task role, and dependency scale.
- **L Lean formalization burden** uses statement complexity, dependency count, symbol density, route labels, and task role.
- **I Research impact** uses core or goal routes, reverse dependency count, task role, and route-graph position.
- **E Verification maturity** uses proved, closed, and refuted status, available evidence, and public rating records.
- **T Near-term tractability** uses M and L together with task state and hard or challenge flags. It is a prioritization signal, not a probability of success.

The fixed aggregate score is

`P = 0.24M + 0.22L + 0.20I + 0.18T + 0.16E`

The snapshot uses these rarity bands.

| Tier | Aggregate score |
| --- | ---: |
| UR | P ≥ 67 |
| SSR | 61 ≤ P < 67 |
| SR | 53 ≤ P < 61 |
| R | 42 ≤ P < 53 |
| N | P < 42 |

### Tier counts

| Scope | UR | SSR | SR | R | N | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All 21,170 tasks | 81 | 1,437 | 5,031 | 11,639 | 2,982 | 21,170 |
| Goldbach 11,008 tasks | 40 | 693 | 2,664 | 6,349 | 1,262 | 11,008 |

The boundaries are calibrated labels for this frozen snapshot and formula. They are triage labels, not mathematical facts, and they do not mean that a task has been proved.

### Data sources and reconciliation

- The desk directory comes from the [Goldbach desks API](https://www.goldbach.tech/api/v1/desks).
- The complete rating-board inventory comes from the [Goldbach task ratings board API](https://www.goldbach.tech/api/v1/task-ratings/board).
- Public paginated task pages add route, dependency, role, hard, and challenge fields.
- The reconciled inventory contains 42 desks and 21,170 unique task IDs.
- The Goldbach desk contains 11,008 tasks, with 7,988 proved, 1,786 open, 846 closed, and 388 refuted.
- Eight `L-goldbach-cut-*` closed rows appear on the rating board but not on the public paginated task pages. They are included and marked with `source_class=rating_board_only`.

### Usage

1. Use `goldbach_battle_ratings_all.csv` for row-level filtering.
2. Use the JSONL files for programs and filter by `desk`, `status`, `rarity`, `power`, or `score_warning`.
3. Start with `goldbach_open_review_queue.csv` for research prioritization.
4. Read `goldbach_battle_rubric.md` for the scoring definition and `goldbach_battle_report.md` for the full audit context.
5. The `source_url` field preserves a task or source link, `fetched_utc` records collection time, and `rule_version` records the scoring-rule version.

CSV filtering example. This selects open Goldbach tasks rated UR or SSR and prints the top 20 by aggregate power.

```python
import csv

with open('goldbach_battle_ratings_all.csv', encoding='utf-8-sig', newline='') as f:
    rows = csv.DictReader(f)
    selected = [
        row for row in rows
        if row['desk'] == 'goldbach'
        and row['status'] == 'open'
        and row['rarity'] in {'UR', 'SSR'}
    ]

for row in sorted(selected, key=lambda r: float(r['power']), reverse=True)[:20]:
    print(row['task_id'], row['rarity'], row['power'], row['plain_zh'])
```

### Rigor and limitations

- The pipeline is a deterministic snapshot. The same inputs and rule version produce the same output.
- Task IDs were checked for uniqueness, and desk totals reconcile with the row-level export.
- The rating uses public metadata and task-structure fields. It is not a fresh Lean recompilation of every proof and it is not a line-by-line expert review of every mathematical statement.
- E describes public verification maturity. A proved label should not be read as a claim that this environment has just recompiled the proof.
- Existing human and AI ratings are sparse and should not be treated as a complete consensus.
- The third-party operational instructions shown in the attached image were not treated as task facts. This project keeps an auditable local export and did not transmit data to a third-party community or external database.