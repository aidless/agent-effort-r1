# agent-effort-r1 · 五问 full 级（独立复测版） · 2026-12-04

<!-- 来源: 本文件所有数字均由本轮实跑命令产出，行内标注；审计对象 `HEAD=061071902374`，工作树 11 个 M + 1 个未跟踪 .bak -->

题面唯一载体：`python3 scripts/five_questions.py prompt --project agent-effort-r1`（正文在 `.agent-memory/prompts/five-questions.md`）。
审计对象：本仓 `HEAD=061071902374`（`git rev-parse --short=12 HEAD`），开工时 `git status --porcelain` 为 11 个 `M`（`paper/main.tex`、`paper/main.pdf`、`paper/main.fls`、`paper/main.fdb_latexmk`、`paper/tables/allocation.tex`、`reports/{compile,hallucination,stats,style,taint,tmlr}.md`）+ 1 个未跟踪 `paper/main.tex.bak-20261124T075806Z-before-v2-a8`。
**只审不改**：功能代码/数据零改动；`git diff --stat results/` 为空（`results/stats.json` 与 HEAD 逐字节相同，sha256 `60388d9b98ff…`）。所有插桩/变体在 `/tmp/fq_*` 副本完成，未 commit、未 push。唯一的仓内副作用是跑门禁本身会重写 `reports/*.md`（既有行为，见 §3.9），该 6 个文件开工前已是 `M`。

## verifier（逐条可复跑的判据）

```
python3 scripts/resource-guard.py --check                        -> exit 2（crit，磁盘闸）
python3 -m pytest -q tests                                       -> 2 passed in 6.77s
python3 analysis.py .                                            -> recompute checks passed: True，wall 4.52 s
python3 eval/run_cases.py                                        -> 19/20，exit 1，wall 4.77 s
python3 scripts/run_acceptance_gates.py gates_config.json        -> TOTAL: 18/31 PASS，exit 1，wall 17.70 s
python3 scripts/build_evidence_manifest.py . --verify evidence_manifest.json
                                                                 -> 131 PASS / 20 FAIL / 30 WARN，exit 1
python3 scripts/check_tmlr_compliance.py .                       -> 17 findings / 13 failures，exit 1
python3 scripts/run_acceptance_gates.py --selftest               -> file_exists present=True absent=False: PASS（只覆盖 1/6 类）
```

---

## 第 1 节：性能 ×100 —— **不采纳**（实测中位 **4.01×**，100× 在算术上不可达）

### 基线分解（先测再动手）
本机不是干净机器：`python3 scripts/resource-guard.py --check` 报 **exit 2**，`--once --json` 唯一 reason 是 **磁盘 `/` 已用 95.81%、只剩 19.38G**（`来源: python3 scripts/resource-guard.py --once --json`）。故所有重活 `nice -n 10`。

冷启动/导入地板（`/tmp/fq_effort_work`，各 2–3 次）：

| 开销 | 实测 |
|---|---|
| `python3 -c pass` | `0.10 s` |
| `import numpy` | `0.43–0.49 s` |
| `import scipy.stats` | `2.70–2.91 s` |
| `results/` 20 个 json 全载入 | `0.1901 s` |

`analysis.py .` 实测 `wall=4.52 s user=1.75 sys=0.19 maxrss=102708 KB`（`来源: /usr/bin/time -v python3 analysis.py .`）。cProfile 显示瓶颈是单一 import：`2208824 function calls in 26.387 seconds`，其中 `analysis.py:44(exact_ci)` 15 次调用 cumtime `23.966 s`，`_stats_py.py:1(<module>)` 占 `20.777 s`（`来源: python3 -m cProfile -s cumtime analysis.py .`）。即 **`analysis.py:52` 的 `from scipy.stats import binomtest` 就是全部**，而它只用到「二项分布精确置信区间」一件事。

### 反事实实现与实测
变体 `analysis_noscipy.py`：`math.lgamma` + Lentz 连分式 `_betacf` + 二分 90 次手写 Clopper–Pearson（k=0→lo=0，k=n→hi=1）。

- 数值正确性：**104 组 (k,n) 与 `scipy.stats.binomtest(...).proportion_ci(method="exact")` 最大绝对差 `6.661338147750939e-16`**（最差在 `(17,48)`），104 次调用合计 `3.62 s`（`来源: /tmp/fq_effort_work/equiv.py`）。
- 端到端交替 A/B 各 5 跑（避免机器抖动污染）：orig `[3.72,3.13,2.52,2.68,3.40]` 中位 **3.13 s**；fast `[0.75,0.86,0.60,0.78,1.20]` 中位 **0.78 s** ⇒ **speedup 中位 4.01×**，区间 2.10–6.20×（`来源: /tmp/fq_effort_work/ab.txt`）。
- 内存：`maxrss 102840 → 55708 KB`（`来源: /usr/bin/time -v`）。
- 产物等价：原版与变体各跑一次得 `stats.json`，**13 个标量差 ≤ 1 ULP**（最大 `1.6653345369377348e-16`，全部落在 `E3_loop/curve/*/success_rate_ci95_units/{lo95,hi95}` 与 `by_budget_schedule/*/…`）。`tests/test_recompute.py:16-18` 的 `normalize()` 正是 `round(value, 12)`，故 `pytest` 仍 `2 passed`（`来源: /tmp/fq_effort_work` 全量比对脚本，sha256 A=`60388d9b98ff…` vs B=`de70c3f060b3…`）。

### 为什么 100× 不可能
`100×` 要求把 3.13 s 压到 `0.031 s`，而**单次解释器启动就是 0.10 s**、`import numpy` 另占 0.43–0.49 s ⇒ 无论算法怎么改都到不了。去 scipy 后剩 `~0.78 s`，其中启动 0.10 s + numpy 0.45 s + json 0.19 s，已占 95%（`来源: 上述四处实测`）；实测天花板 **4.01×**，把 `boot_ci` 38 次（cProfile 0.217 s）再向量化极限约 5×。

**裁决：不采纳「100×」；采纳「scipy → 手写 Clopper–Pearson」这一项实测 4.01×（+20 行变体，12 位内等价，13 个 ULP 末位差需作者确认）。**

---

## 第 2 节：删掉一半代码 —— **不采纳**（能删的那一半全是证据与实验，等于砍功能面）

计数口径两套并存，都写清（`来源: /tmp/fq_del/repo` 实测）：

| 口径 | 结果 |
|---|---|
| `wc -l` 按文件求和 | **61 个 .py / 15781 行** |
| `read_bytes().count(b"\n")` 求和 | **15776 行**（差 5 行 = 末行无换行的文件） |
| 目录切片 | `scripts/` 38 文件 8023 行、`experiments/` 18 文件 5827 行、`analysis.py` 289、`eval/run_cases.py` 160、`tests/test_recompute.py` 41、`anc/` 2 个 py 1436 行 |

按「谁在真被执行」做 AST import 闭包可达性（`来源: /tmp/fq_del/repo/reach.py`）：

| 种子口径 | 可达文件 | 可达行 | 占比 |
|---|---|---|---|
| CI 实跑（`analysis.py`,`run_cases.py`,`test_recompute.py`,`stats.py`） | 4/61 | 741/15781 | **4.7%** |
| 文档口径（+`run_acceptance_gates.py` + `gates_config` 20 条 cmd + `Makefile`/`README` 提到的 .py，共 15 种子） | 15/61 | 4048/15781 | **25.7%** |
| 不可达（文档口径） | 46 | 11733 | `experiments/` 18 文件 6466 行 + `scripts/` 28 文件 5267 行 |

「一半」是 7889 行，而文档口径可达只有 4048 行 ⇒ **想删一半，必须删掉 11733 行不可达代码中的绝大部分**，而这些正是 `CLAIM_LEDGER.md`（`251736 B`）与 `evidence_manifest.json`（`31770 B`）里每条主张的出处（`来源: ls -l CLAIM_LEDGER.md evidence_manifest.json`）。通用约束第 2 条（不许删功能凑指标）直接作废。

**真死代码只有一小块**（AST 定义 vs 全仓 Name/Attribute 引用）：`scripts/stats.py` 零引用 7 个函数 = `wilcoxon_signed_rank`(65-107)、`friedman_nemenyi`(114-147)、`summarize_multi_seed`(189-208)、`breslow_day`(232-298)、`plot_critical_difference`(305-369)、`plot_forest`(372-408)、`win_tie_loss`(425-441)，共 **283 行**（`来源: python3 -c AST 扫描`）。删后实测：`scripts/stats.py` **441 → 158 行**，全仓 `15776 → 15493 行 `，且 `pytest` `2 passed in 2.25s`、`eval/run_cases.py` 仍 `19/20`、`analysis.py .` 仍 `monotone: True`（`来源: /tmp/fq_del/repo` 三次回归）。另全仓重复字节组 **25 组**（含 `gates_config.json` ≡ `reports/inherited/gates_config.json`，`experiments/h4_real_llm_gx.py` ≡ `anc/experiments/h4_real_llm_gx.py` 均 sha256 `7e2d56e71950…`）。

**裁决：不采纳「删一半」；采纳「删 `stats.py` 那 7 个死函数（-283 行，可删且回归全绿）」这一小块，且它远不构成一半。**

---

## 第 3 节：边界与逻辑漏洞 —— **采纳**（六类逐类扫，**7 条可复现真问题**）

### §3.1【中·潜在】`stale_marker_absent` 在目标文件不存在时判 PASS（失效开放）
`scripts/run_acceptance_gates.py:53-55`：
```python
elif t == "stale_marker_absent":
    pp = p(c["path"])
    text = pp.read_text(encoding="utf-8", errors="ignore") if pp.exists() else ""
    ok = all(m not in text for m in c["markers"])
```
文件不存在 → `""` → `all(m not in "")` 恒 True → PASS。语义是「旧结论标记必须已清除」，文件没了本该 FAIL（否则「删掉带 stale 标记的文件」就是过门最短路径）。
复现（`/tmp/fq_effort_repro/g.json`，2 条 check：真干净文件 + **不存在的文件**）：
```
PASS real clean file
PASS MISSING FILE must not pass
TOTAL: 2/2 PASS      REPRO_EXIT=0
```
**口径诚实说明**：当前 `gates_config.json` 只用 2 种类型（`script_runs` 20 + `file_exists` 11，`来源: json.load(gates_config.json)`），故这是**潜在**漏洞、非活跃；但 engine 已实现该类型（`run_acceptance_gates.py:7`），一旦有人加回就立刻失效开放。

### §3.2【中·潜在】`json_value_equals` 负索引静默通过
`scripts/run_acceptance_gates.py:28-37` 的 `get_jp` 按 `parts` 逐段取下标，未拒负数。复现：`jsonpath="-1"` 对 `[10,20,30]` 取到最后元素 → `PASS neg`（期望非法路径应 FAIL）；越界 `9` → `FAIL`（正确）；对字符串取 `"b"` → `FAIL … string indices must be integers`（fail-closed 正确）。

### §3.3【高·活跃】一条坏正则打死整个 eval 套件
`eval/run_cases.py:104` 的 `re.search(pattern, …)` 无 try。构造一条 `"verify": "README.md::([unclosed"` 的 case → 抛 `re.error: unterminated character set at position 1` traceback 后 `exit 1`（`来源: /tmp/fq_eval_repro`）。19 条好 case 的结论一起丢失，应为「逐条隔离 + 该条记 FAIL」。

### §3.4【高·活跃】`stats.json` 非原子写，读者可读到 0 字节中间态
`analysis.py:252` 的 `with open(os.path.join(res, "stats.json"), "w", …)` 先截断再流式 `json.dump`。复现（`/tmp/fq_race/race2.py`：只给 `json.dump` 加 1.5 s 延迟，10 ms 轮询读者；`open("w")` 未改）：
```
RESULT min_size_seen=0 samples=297 parse_fail_on_small=JSONDecodeError: Expecting value: line 1 column 1 (char 0) final=24892
```
即任何「同时读 `results/stats.json` 的门禁/监控」都可能撞到空文件并判红。改法：`tempfile` 同目录写 + `os.replace`（仓库已有多处 `tempfile` 用法可参照 `scripts/verify_taint.py:168-169`）。

### §3.5【高·活跃】7 条门禁指向仓库外绝对路径，且 CI 从不跑门禁
`gates_config.json:230,242,258,269,286,297,314` 的 `cmd[1]` 是 `/home/liuzewen/.agents/skills/paper-writing-agent/scripts/{extract_novelty_claims,novelty_prescan,novelty_claim_search_gate,freshness_drift}.py`，该目录实测 `ls: cannot access …: No such file or directory`（展开为 7 个 FAIL）。
更贵的是没人发现：`.github/workflows/static-checks.yml` 三步只有 `compileall` + JSON 合法性 + `pytest -q tests`（`来源: sed -n '24,90p' .github/workflows/static-checks.yml`），`pr-checks.yml` 只有 `python -m compileall -q .`；`grep -rn "run_acceptance_gates\|gates_config" .github/workflows/` → **0 命中**。
漂移留痕：`gates_history.jsonl` 20 条，最后一条 `2026-09-12T23:54:52+0800 n_checks=23 n_pass=23 all_pass=True config_sha256=ac3167cc3f8f…`；今天同一套门禁 `TOTAL: 18/31 PASS`，配置 hash 变成 `8ad1dbccfa5e…`（`来源: tail -1 gates_history.jsonl` 与实跑输出）。**从 23/23 掉到 18/31，没有任何人/机器被通知。**
附：`script_runs` 超时合计 `7500 s = 125.0 min`（max 900 s = compile gate），`来源: sum(c.get("timeout",300) for c in checks)`——即真的跑一遍要 2 小时，这正是它进不了 CI 的物理原因。

### §3.6【高·活跃】已提交的报告自己把「幻觉扫描」门禁弄红
`scripts/scan_hallucination.py:225-230` 把任何 `scripts/xxx.py` 形式的 token 当作「必须存在于本仓根」的方法文件，不存在即 `err_files`。而本文件（`notes/five-questions-2026-12-04.md`，已在 `0610719` 提交）第 3 行引用了 `scripts/five_questions.py`——该脚本在**工作区根**、不在项目根。实测 `reports/hallucination.md` 从 `- none` 变成：
```
## (E) Hallucinated Methodology: named method files missing
- scripts/five_questions.py@notes/five-questions-2026-12-04.md
```
并 `exit 1`（`来源: python3 scripts/scan_hallucination.py . --fail-on-error`；重跑两次文件逐字节相同，见 §3.9）。**这是自指的**：写五问报告 → 幻觉门禁红；门禁把「过程文档引用仓库外脚本」误判成「方法文件缺失」。

### §3.7【高·活跃】提交的绿报告与工作树不一致（20/20 vs 19/20）
`eval/run-report.json` 提交态写 `total 20 / passed 20 / failed 0`，其中 `DOC-02 {ok:true}`；实测同一仓库 **19/20**，唯一失败 `[FAIL] DOC-02 docs-paper: 未命中`（`来源: python3 eval/run_cases.py`）。原因是 `eval/cases.jsonl:19` 的断言 `paper/main.tex::yields a modeled token-cost ratio of 3\.44` 已被作者在途改动改掉：
```
git show HEAD:paper/main.tex | grep -c -F "yields a modeled token-cost ratio of 3.44"  -> 1
grep -c -F "yields a modeled token-cost ratio of 3.44" paper/main.tex                    -> 0
# 现文（paper/main.tex:18）为：yields a token-cost ratio of 3.44 (modeled / assumption-based, not measured)
```
这条案例是**有效探针**（抓住了真实措辞改动），过期的是那份 20/20 的绿报告。

### §3.8【中·活跃】TMLR 合规：匿名化真实缺口 + G4 假阳
`python3 scripts/check_tmlr_compliance.py .` → 17 findings / 13 failures（`来源: 实跑`）：
- `[G1] FAIL \usepackage[preprint]{tmlr} @ paper/main.tex`（要求无选项 = 去匿名）
- `[G3] FAIL email '17353895263@163.com'` 与身份块 `\author{Zewen Liu \\ Independent Researcher …` @ `paper/main.tex:12`；同两条也命中 `WORKING_NOTES_ARXIV.md:3` 与本报告 `notes/five-questions-2026-12-04.md:147`
- `[G4] FAIL real url` 3 条是**假阳**：`https://github.com/aidless/agent-effort-r1/actions/workflows/static-checks.yml @ README.md:3`、`…/security/advisories/new @ SECURITY.md:9`、`https://docs.pytest.org/… @ .pytest_cache/README.md:8`（前两条是本仓自己的徽章与安全通道，按它改就得删徽章）
（`research_audit` 对 `paper/main.pdf` 判 pass、无作者元数据 ⇒ 泄露只在源文件与笔记，不在交付 PDF。）

### §3.9【中·行为】门禁有写副作用，且报告是「树的纯函数」
`scripts/{scan_hallucination,check_writing_style,scan_stats_consistency,verify_taint,check_tmlr_compliance}.py` 都会 `out.write_text(report)` 到 `reports/`。跑门禁后 `reports/{compile,hallucination,stats,style,taint,tmlr}.md` 的 mtime 变为 `22:31:16–17`（`来源: ls --time-style=+%H:%M:%S`）。**好消息**：同一棵树重跑，产物逐字节相同（`cp` 后重跑 `diff -q` → 无差异），故这 6 个文件是「树的纯函数」，可安全重生成；它们开工前已是 `M`。

### 六类逐类枚举（口径：全仓 61 个 .py + 5 个 workflow + `gates_config.json` 31 条）
- **输入域**：坏 JSON / 缺字段 → 抛异常 → 非 0 → FAIL，fail-closed 正确；`file_exists`/`hash_matches` 亦 fail-closed。**命中 §3.3（坏正则打死全套）、§3.2（负索引）**。
- **并发**：`grep -rn "threading\|asyncio\|multiprocess" scripts experiments analysis.py` 仅 `experiments/e1b_agent_primitives.py:231-234` 一个 loopback HTTP 服务线程与门禁无关；门禁是顺序 `subprocess.run`。但**生产者的写与读者的读存在竞态 → §3.4**。
- **失败注入**：`script_runs` 的 `except TimeoutExpired` 判 FAIL（正确）；`stale_marker_absent` 缺文件判 PASS（**§3.1**）。
- **资源上限**：每条 `script_runs` 有 `timeout`（默认 300 s，compile 900 s），合计 7500 s，无内存上限；机器侧磁盘 `/` 95.81% 触发 `resource-guard` crit（**§3.5 的物理后果**）。
- **时序**：`stats.json` 非原子（§3.4）、`run-report.json` 陈旧（§3.7）、`gates_history.jsonl` 最后一条停在 `2026-09-12`（§3.5）。
- **权限**：CLI 无鉴权/提权/凭据路径，不适用；但**依赖边界**上 7 条门禁依赖仓库外文件（§3.5），等同「无权限也要假装有」。

**裁决：采纳。7 条真漏洞全部带 path:line + 复现命令 + 复现输出；其中 §3.1/§3.2 如实标注为「潜在（engine 有、config 未用）」，不夸大为活跃漏洞。**

---

## 第 4 节：假设无限时间重审方案 —— **采纳**（最贵的决定错了，但迁移成本低）

### 最贵的那个决定
**把「这份稿子可信吗」外包给「31 条门禁 + 散文正则」，却没有任何东西保证门禁在跑、也没有任何东西保证门禁判的是产物。** 三条硬证据互锁：
1. 门禁**不在 CI**（§3.5，`grep` 0 命中），于是 23/23 → 18/31 的漂移无人知晓（`gates_history.jsonl` 最后一条 2026-09-12）。
2. 31 条里有 7 条指向仓库外绝对路径，**永久红**，等于把信噪比压到 18/31；而 `script_runs` 合计 125.0 min，物理上进不了 CI（`来源: sum(timeout)`）。
3. 真正的数值一致性靠 `analysis.py` 的 `wls_agreement`（`recompute checks passed: True`）与 `verify_claim_ledger.py`（在门禁里且 PASS），但 `scan_stats_consistency.py:4-6` 自己声明「**It does NOT recompute results from raw data … it verifies that the numbers the paper itself reports are coherent and APA-plausible**」——即「统计一致性门禁」只查内部自洽，**不查论文的 30 个 2 位小数是否等于 `results/` 里的值**（`来源: sed -n '1,10p' scripts/scan_stats_consistency.py` 与 `grep -oE "[0-9]+\.[0-9]+" paper/main.tex | wc -l` = 51 个数、30 个 2 位以上小数）。
再叠加 `CLAIM_LEDGER.md` 表头自述：「**Scalar checks verify recomputation fields, not the truth of historical execution or a scientific contribution**」——连台账都不宣称判定真实性。三条合起来就是：**这套体系的产出是「一份能被机器判绿的稿子」，不是「一份被验证过的稿子」**。

### 重做清单（真该改 vs 只是更优雅）
| # | 决定 | 尤其 | 迁移成本 | 回滚点 |
|---|---|---|---|---|
| 1 | 门禁只跑**仓库内**脚本：外部 4 个技能脚本 vendor 进 `scripts/` 并记 sha256，或删掉该 check | **真该改**（7/31 永久红 = 噪音） | 小：改配置 + 拷 4 文件 | `gates_config.json` 单文件回退 |
| 2 | CI 挂 `run_acceptance_gates.py`（allowlist 已绿的 check；先拆 compile gate 到独立 workflow 避开 900 s） | **真该改**（不回 CI，漂移永不可见） | 中：拆 workflow + allowlist | 删步骤 + 还原 yml |
| 3 | 把「统计一致性」从散文正则升级为**结构性断言**：从 `results/stats.json` 现算再比论文数值（约 30 个数） | **真该改**（这是「可信」的定义） | 中：新增 1 个 `json_value_equals` 循环或脚本 | 新脚本可整文件删除 |
| 4 | 检查类型收敛：6 类里只用 2 类（`file_exists`/`script_runs`），`stale_marker_absent`/`json_value_equals`/`hash_matches`/`zip_entries_include` 要么补齐反证要么删 | 真该改（§3.1/§3.2 正是未用类型里的 bug） | 小 | 单文件 |
| 5 | `stats.json` 原子写（`tempfile`+`os.replace`） | 真该改（§3.4 已复现 0 字节态） | 极小：3 行 | `analysis.py` 单点回退 |
| 6 | 把 `anc/`（2.6M、25 文件、1436 行 py）改由 git tag 承载 | 只是更优雅 | 中（迁历史） | 无需 |

与第 1/2 节交叉：**以上没有一条改变「4.01× 已是天花板」或「删一半=删证据」**——它们改的是门禁的可信度，不是运行时性能或代码体积。与第 5 节交叉：P1–P4 就是上表 1/2/5/3 的落地。

---

## 第 5 节：顶级工程师打磨 —— **采纳 5 项**（只列有判据差距的）

| 项 | 现状证据（可复算） | 改法 | 判据（怎么算做到了） |
|---|---|---|---|
| P1 门禁外部路径 | 7 条 `cmd[1]` 指向 `/home/liuzewen/.agents/…`，`ls` 不存在（`gates_config.json:230,242,258,269,286,297,314`） | vendor 或删除 | `grep -c "/home/liuzewen/.agents" gates_config.json` = 0，且 `run_acceptance_gates` 从 18/31 → ≥25/31 |
| P2 门禁进 CI | `grep -rn run_acceptance_gates .github/workflows/` = 0 | 加 workflow 步骤 + allowlist | 该 workflow 在 PR 上跑，故意弄红一条必 FAIL |
| P3 `--selftest` 反证覆盖 | 6 类 check 只测 `file_exists` present/absent（`run_acceptance_gates.py:94-95,113`），实测 `selftest: file_exists present=True absent=False: PASS` | 补 5 类注入反证（stale_marker 缺文件必 FAIL 等） | `--selftest` 输出 `6/6 types`，且 §3.1 复现脚本从 `exit 0` 变 `exit 1` |
| P4 `stats.json` 原子写 | §3.4 复现 `min_size_seen=0` + `JSONDecodeError` | `tempfile`+`os.replace` | 同一 race 脚本复现 `min_size_seen=24892`、无 `JSONDecodeError` |
| P5 过期绿报告 | `eval/run-report.json` 20/20 vs 实测 19/20 | CI 内重生成；或提交前 `git diff --exit-code` 校验 | 报告与树同版本，`DOC-02` 与 `paper/main.tex` 措辞同步 |

补充（可测试性结论）：**engine 实现了 6 种 check，config 只用 2 种，selftest 只覆盖 1 种**（`来源: run_acceptance_gates.py:41-68` 与 `Counter(x["type"] for x in checks)`）。§3.1/§3.2 两个 bug 正好落在「实现了但没反证、也没在用」的那 4 种里——这不是巧合，是没有反证的门就会烂。

---

## 待办 / 未做

1. **[高]** P1：`gates_config.json` 去绝对路径（7 条），目标是 0 条 + 门禁从 18/31 升到 ≥25/31。
2. **[高]** P3：`stale_marker_absent` 改 fail-closed（`pp.exists()` 为 False 即 FAIL，2 行）；复现脚本 `/tmp/fq_effort_repro/g.json` 期望由 `2/2 PASS exit 0` 变 `1 PASS 1 FAIL exit 1`。
3. **[高]** `eval/run_cases.py:104` 正则加 try，逐条隔离（§3.3）。
4. **[高]** P4：`analysis.py:252` 改原子写（§3.4）。
5. **[高]** P5 + P2：`eval/run-report.json` 重生成并纳入 CI；`run_acceptance_gates` 进 CI（allowlist）。
6. **[中]** P4-b 匿名单轨：按 TMLR 双盲去掉 `[preprint]` 与 author 块（`paper/main.tex:3,12`），或明确 preprint 并让 G1/G3 对 preprint 免检；G4 加白名单（本仓 URL）。
7. **[中]** §3.6 自指：`scan_hallucination.py:225-230` 对「过程文档（`notes/`）引用的仓库外脚本」应豁免，否则写报告即弄红门禁。
8. **[中]** 刷新 `evidence_manifest.json`：`--verify` 现 `20 FAIL`（`analysis.py`、`experiments/*`、`paper/main.*` 均为清单快照后的已提交改动），需单独 commit 便于回滚。
9. **[低]** 删 `scripts/stats.py` 那 7 个死函数（-283 行，回归已验绿）；`scripts/stats.py:54` 与 `analysis.py:52` 去 scipy（4.01×，13 个 ULP 末位需作者确认）。
10. **[未做]** `paper/main.tex` 等 11 个在途改动属作者工作，本轮零触碰。
11. **[未测量]** 真实 LLM 端点数字（`h4_real_llm_gx_qwen3_*`）需端点与长跑，超出亚分钟/CPU 约束，沿用 `results/` 记录值。

**一句话总结：五问里第 1、2 条都不采纳（实测天花板 4.01×、删一半只能是证据面），第 3、4、5 条采纳；最贵的错不是性能也不是体积，而是「可信度」被写成一套从不进 CI、7 条永久红、且只查内部自洽的门禁——今天它就停在 18/31 而无人知晓，还被一份自己弄红门禁的报告照着。**
