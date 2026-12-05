# agent-effort-r1 · 五问 full 级 · 2026-12-04

题面：`python3 scripts/five_questions.py prompt --project agent-effort-r1`（唯一载体 `.agent-memory/prompts/five-questions.md`）。
审计基线：本仓 `HEAD=92048d6`，开工时 `git status --porcelain` 有 12 个未提交改动（含 `paper/main.tex`、`paper/main.pdf`、`paper/tables/allocation.tex`）。所有实验在 `/tmp/fq_effort/` 副本与进程内插桩完成，**报告落盘前对功能代码的唯一改动见第 3 节 §3.4（已本地 commit `a79fbf3`，未 push）**。

## 基线（改动前，全部可复算）

| 命令 | 结果 |
|---|---|
| `python3 -m pytest -q tests` | `2 passed in 1.94s` |
| `python3 analysis.py .` | 2.66 / 1.97 / 1.77 s（冷/热/热），maxrss 103548 KB，`recompute checks passed: True` |
| `python3 eval/run_cases.py` | **19/20**，`[FAIL] DOC-02 docs-paper: 未命中`，wall 3.46–4.02 s |
| `python3 scripts/run_acceptance_gates.py gates_config.json` | **18/31 PASS**，`exit 1`，wall 7.52 s，`config_sha256=8ad1dbccfa5e…` |
| `python3 scripts/check_h4_claims.py . --selftest`（Makefile `eval` 目标） | exit 0，0.09 s，4 条注入反证全被拒 |

---

## 第 1 节：性能 ×100 —— **不采纳**（实测 **2.77×**，100× 在算术上不可达）

### 基线分解
`analysis.py .` 热态 1.77 s。进程内插桩（`/tmp/fq_effort/timed/analysis.py`，计时包住 `exact_ci()` 的 scipy 导入）：

```
scipy.stats import: 1.310 s
scipy.stats import: 1.371 s
scipy.stats import: 1.299 s
（第二次调用起 0.000 s —— 模块已缓存）
```

即 `analysis.py:44-57` 的 `exact_ci()` 里那一行 **`from scipy.stats import binomtest`（analysis.py:52）占 1.8 s 总时长的 73%**，而它只用到「二项分布尾概率」这一件事。

### 反事实实现与实测
`/tmp/fq_effort/analysis_noscipy.py`：用 `math.lgamma` + 二分法手写 Clopper–Pearson（80 次迭代，k=0 → lo=0，k=n → hi=1）。

- 数值正确性：**15 组 (k,n) 与 `scipy.stats.binomtest` 的最大绝对差 4.44e-16**；15 次调用合计 6.06 ms。
- 端到端：orig `2.66/1.97/1.77 s` vs fast `0.69/0.84/0.62 s`（热态 **1.77 → 0.65 s = 2.77×**），maxrss 103548 → 55272 KB。
- 产物等价：`results/stats.json` 的 payload（`round(x,12)` 归一后）**完全相等**；仅 13 处区间端点末位差 1 ULP（`0.36941664755281917` → `…92`、`0.6305833524471808` → `…04`，|Δ|≤4.4e-16），字节 24892 vs 24889。`tests/test_recompute.py:15` 的 `normalize()` 正是 `round(x,12)`，故仍判等（实测 `pytest` 2 passed）。

### 为什么 100× 不可能
剩 0.65 s = python 启动 0.11 s（`python3 -c pass`）+ numpy 导入 0.10–0.21 s + 四次 JSON 载入 0.008 s + `boot_ci` 38 次 0.15–0.25 s。
`1.8 / 100 = 0.018 s < 单次解释器启动 0.11 s` ⇒ **无论算法怎么优化都到不了 100×**，天花板约 2.8×（若再把 38 次 bootstrap 也内联，约 3.5×）。

### 被测量推翻的猜测（记下来，防下次重犯）
`scripts/stats.py:176-178` 的 `[np.mean(rng.choices(...)) for _ in range(n_boot)]` 看起来有 100× 空间。实测（960 值 × 1000 次重采样，各 3 次取最小）：循环 103.2 ms / `a[idx].mean(axis=1)` 48.1 ms / `a[idx].sum(axis=1)/n` 31.5 ms = **2.1–3.3×**。瓶颈在 `rng.integers(0,960,(1000,960))` 的 5.7 ms + 内存带宽，不在 Python 循环。

### 顺带测到的同源瓶颈（不进本轮改动）
`eval/run_cases.py` 3.5 s 里 **1596.6 ms 来自单条 SP-01**（`from scripts.stats import mcnemar_scipy` → `scripts/stats.py:54` 的 lazily `from scipy.stats import binomtest`），E1-01 193.3 ms（numpy 导入），其余 16 条合计 < 50 ms。同一处依赖，同一份收益。

**裁决：不采纳「100×」这个目标；采纳「scipy → 手写 Clopper–Pearson」这一项 2.77×（改动 20 行，产物 12 位内等价）。**

---

## 第 2 节：删掉一半代码 —— **不采纳**（删的一半只可能是证据与实验，等于删功能面）

计数（`find` + `wc` 实测）：全仓 **61 个 .py，15767 行**（scripts 8023 / experiments 5813 / analysis.py 289 / eval 160 / tests 41）。

按「谁在验收链上」分类（脚本用 AST import 闭包展开本地模块）：

| 类别 | 文件 | 行数 | 占比 |
|---|---|---|---|
| 门禁/复核执行链（gates_config 的脚本 + analysis.py + eval + tests，含 import 闭包） | 12 | **3089** | 19.6% |
| 其中 `experiments/extract_v41_effort_evidence.py`（被门禁直接调用） | 1 | 532 | 3.4% |
| 零引用脚本（全仓 grep 文件名除自身外 0 命中），如 check_judge_calibration / draft_rebuttal / switch_project / validate_judge_output | 13 | **1804** | 11.4% |
| 一次性实验驱动（不在任何执行链，只产出一次 results/） | 17 | **5281** | 33.5%（`wc -l` 逐文件口径） |

一半是 7884 行，而执行链只有 3621 行 ⇒ 想「删一半」必须删掉 17 个一次性实验驱动 + 13 个零引用人工工具 + `anc/` 归档。这些正是 `CLAIM_LEDGER.md`（251 KB）与 `evidence_manifest.json` 里每条主张的出处，删掉等于把「可复算」这个功能面砍掉 —— 通用约束第 2 条直接作废。

**真死代码**：只找到 1 处低风险冗余（`scripts/verify_tree_diff.py` 等零引用脚本是「人工工具」，不是死码，删了会削弱审稿时的取证能力）。**裁决：不采纳。**

---

## 第 3 节：边界与逻辑漏洞 —— **采纳**（6 类逐类扫，命中 5 条真问题，1 条已当场修）

### §3.1 【严重】门禁失效开放：目标文件不存在时 `stale_marker_absent` 判 PASS
`scripts/run_acceptance_gates.py:52-55`：

```python
elif c["type"] == "stale_marker_absent":
    text = "\n".join(pp.read_text(...) for pp in paths if pp.exists())   # 不存在的文件被静默跳过
    ok = all(m not in text for m in markers)
```

文件不存在 → `""` → `all(m not in "")` = True → **PASS**。这个 check 的语义是「旧结论标记必须已清除」，它与 `file_exists` 是**互斥**的写法：`file_exists` 证明文件在，`stale_marker_absent` 只在文件在时才有意义；文件没了，本该 FAIL（否则「删掉那份带 stale 标记的文件」就是通过门禁的最短路径）。

复现（`/tmp/fq_effort/gates_repro/g.json`，3 条 check：真实干净文件 / **不存在的文件** / 干扰项）：

```
PASS  stale marker gone                                  <- real.tex（真干净）
PASS  MISSING FILE must not pass                         <- does-not-exist.tex（根本不存在）
PASS  distractor
TOTAL: 3/3 PASS
exit=0
```

### §3.2 【高】门禁锈蚀：31 条 check 里 8 条指向已不存在的外部绝对路径，且 CI 从不跑门禁
`gates_config.json` 的 7 条 `script_runs` 指向 `/home/liuzewen/.agents/skills/paper-writing-agent/scripts/{novelty_prescan,extract_novelty_claims,novelty_claim_search_gate,freshness_drift}.py`，实测 `ls: cannot access ...: No such file or directory`（展开成 8 个 FAIL）。
`gates_history.jsonl` 20 条记录，最后一条 `2026-09-12T23:54:52+0800 n_pass=23/23 all_pass=True cfg=ac3167cc3f8f`；今天同一套门禁是 **19/31**（配置 hash 已变 `8ad1dbccfa5e`）。而 `.github/workflows/static-checks.yml` 只跑 compileall + JSON 合法性 + `pytest -q tests`，**从不运行这 31 条验收门禁** ⇒ 门禁从 23/23 掉到 18/31 没有任何人/机器发现。

### §3.3 【高】提交的证据报告与工作树不一致；工作树有 12 个未提交改动（含稿件正文）
`eval/run-report.json` 提交态写 `total 20 / passed 20 / failed 0`，实测 **19/20**。
唯一失败项 DOC-02 期望 `paper/main.tex::yields a modeled token-cost ratio of 3\.44`：

```
git show HEAD:paper/main.tex | grep -c "yields a modeled token-cost ratio of 3\.44"   -> 1
grep -c "yields a modeled token-cost ratio of 3\.44" paper/main.tex                    -> 0
grep -c "yields a token-cost ratio of 3\.44" paper/main.tex                            -> 1
```

即未提交的改动（`paper/main.tex:18`）把 "modeled" 挪进了后置括号 `(modeled / assumption-based, not measured)`。**这条案例是有效探针**（它抓到了真实的措辞改动），过期的是 `eval/run-report.json`——一份 20/20 的绿报告配着一个 19/20 的树，正是「评审看到的是上一次的状态」。

### §3.4 【已修】共享证据路径在搬迁后失效，导致「源引文逐字复核」门禁永久红
`experiments/extract_v41_effort_evidence.py` 每次 exit 3：

```
FATAL: source hash drift: 83ff9378c614… != ac24848a4dee…
```

根因不是文件漂移，是路径：

- `experiments/extract_v41_effort_evidence.py:37-39` 把共享源写成 `<PAPER_DIR>/../_shared/evidence/V41FLASH_TechReport.txt`，只在「本仓在 papers 队列**里面**」时成立；
- 本仓现在**与队列平级**（真实位置 `<workspace>/papers/_shared/evidence/V41FLASH_TechReport.txt`，`sha256 = ac24848a…`，163821 B，`wc -l = 3791`）；
- 探不到 → `os.path.exists(REPORT_SHARED)` 为 False → 回落到包内 `evidence/V41FLASH_TechReport.txt`，而该文件是 **867 字节的指针桩**（`# V41FLASH_TechReport.txt (pointer stub)`），`sha256 = 83ff9378…` ⇒ 哈希门必然红。

修复（`a79fbf3`，16 增 2 删，只改路径探测，SHA-256 fail-closed 语义不变）：探两个候选布局 `../_shared` 与 `../papers/_shared`。

验证（改后逐条跑）：

```
$ python3 experiments/extract_v41_effort_evidence.py        -> exit 0
  sha256(report)      = ac24848a4dee30669b9caac6ca05b62d7186e4c546add099ccc906065288abf3
  n_lines_lf          = 3791
  n_page_breaks       = 51
  quotes              = 40 all substrings found
  numeric_facts       = 19
$ git status --porcelain evidence/                          -> （空）
     ⇒ 重生成的 evidence/v41flash_effort_control.json 与 HEAD 版本逐字节相同
$ python3 scripts/run_acceptance_gates.py gates_config.json -> TOTAL: 19/31 PASS（原 18/31）
$ python3 -m pytest -q tests                                -> 2 passed in 1.91s
$ python3 analysis.py .                                     -> recompute checks passed: True
```

「重生成产物与提交版逐字节相同」是这次修复最强的判据：它证明被引用的证据从未损坏，坏的只是取数路径。

### §3.5 【中】匿名化：源文件里有作者与未展开占位符，PDF 元数据反而是干净的
```
paper/main.tex:3    \usepackage[preprint]{tmlr}            <- preprint 选项 = 去匿名
paper/main.tex:12   \author{Zewen Liu \\ Independent Researcher \\ \texttt{17353895263@163.com}}
WORKING_NOTES_ARXIV.md:3  同样含 {{EMAIL_…}} 占位符
```
`scripts/check_tmlr_compliance.py` 已判红（exit 1，G1/G3 三条 finding）。而 `research_audit` 对 `paper/main.pdf` 的结论是 **pass**（11 页、`creator=LaTeX with hyperref`、无作者元数据）——说明泄露只在**源文件与工作笔记**，不在交付 PDF。两处需二选一：要么按 TMLR 匿名投稿（去掉 `[preprint]` 与 author 块），要么明确这是 preprint 并让 G1/G3 对 preprint 免检。

### §3.6 【中】门禁假阳：TMLR 合规闸把仓库自己的 URL 判成违规
`check_tmlr_compliance.py` G4 输出：
```
real url  https://github.com/aidless/agent-effort-r1/actions/workflows/static-checks.yml @ README.md:3
real url  https://github.com/aidless/agent-effort-r1/security/advisories/new @ SECURITY.md:9
real url  https://docs.pytest.org/en/stable/… @ .pytest_cache/README.md:8
```
前两条是本院仓库自己的徽章与安全通道，第三条是被 `--exclude-dir` 漏掉的缓存目录。若真按它改，会把 README 徽章删掉——典型「门禁要求你破坏正确性」的假阳。同类：`check_writing_style.py` exit 1，两条 finding 是 `paper/main.tex:113` 的 'proves' 与 `:142` 的 'guarantee'（措辞级，可改可接受）。

### 其余三类：**已查，无命中**
- **并发**：全仓无线程/async/多进程（`grep -rn "threading\|asyncio\|multiprocess" scripts experiments analysis.py` 无命中），门禁是顺序 `subprocess.run`，无竞态面。
- **权限**：CLI 无鉴权/提权路径（无 sudo、无网络写、无凭据读取），不适用。
- **输入域**：坏 JSON / 缺字段 → 抛异常 → `script_runs` 非 0 → FAIL，**fail-closed 正确**；`file_exists`/`hash_matches` 也是 fail-closed。唯一 fail-open 的就是 §3.1。
- **资源上限**：`script_runs` 有 `timeout`（默认 300 s，compile gate 900 s），`except TimeoutExpired` 判 FAIL，正确。

---

## 第 4 节：假设无限时间重审方案 —— **采纳**（最贵的决定错了，但迁移成本低）

### 最贵的一个决定
**把「这份稿子是否可信」写成「对 20 条散文正则 + 31 条（含 8 条指向仓库外绝对路径的）命令」的验收，而不是对产物做结构性断言。**
证据：§3.2 的 8 条外部路径、§3.3 的措辞正则（`yields a modeled token-cost ratio of 3\.44`——作者改一个词就红，而真正要紧的 3.44 是否与 `results/` 一致，正则不管）、§3.6 的 G4 假阳。
`research_numbers` 对这份稿子的实测也印证了这一点：`verdict=pass`，但 `paper_numbers=209 / data_numbers=0` —— **它一个数也没从 JSON 里对上，这个 pass 是空的**。真正的数值一致性来自 `analysis.py` 的 `wls_agreement`（`recompute checks passed: True`），那才是该当门禁的东西。

### 重做清单（含真该改 vs 只是更优雅）
| # | 决定 | 尤其 | 迁移成本 | 回滚点 |
|---|---|---|---|---|
| 1 | 门禁只跑**仓库内**脚本；外部技能脚本要么 vendor 进 `scripts/` 并记 hash，要么删掉该 check | **真该改**（现在 8/31 永久红，等于噪音） | 小：改配置 + 拷 4 个脚本 | `gates_config.json` 单文件回退 |
| 2 | 措辞类断言改成**数值断言**（从 `results/` 现算再比），措辞留给 writing-style 的 WARN | **真该改** | 中：重写 eval/cases.jsonl 里 ~6 条 doc 类 | `eval/cases.jsonl` + `run-report.json` 一起回退 |
| 3 | check 类型收敛到 4 种（`file_exists`/`script_runs`/`json_value_equals`/`hash_matches`），删掉 `stale_marker_absent`（语义被 `file_exists` + `script_runs` 覆盖） | 真该改（它正是 §3.1 失效开放的那一个） | 小 | 单文件 |
| 4 | CI 挂 `run_acceptance_gates.py`（allowlist 已绿的 check） | 真该改 | 小：一个 workflow 步骤 | 删步骤 |
| 5 | 把 `anc/` 归档改用 git tag/分支承载 | 只是更优雅 | 中（要迁历史） | 无需 |

与第 1 节交叉：**这些改动都不影响「2.77× 已是天花板」**——它们改的是门禁的可信度，不是运行时性能。

---

## 第 5 节：顶级工程师打磨 —— **采纳 5 项**（1 项已完成）

| 项 | 现状证据 | 改法 | 验证方式 | 状态 |
|---|---|---|---|---|
| P0 共享证据路径 | §3.4 `FATAL: source hash drift`，门禁永久红 | 探测两种布局 | 重生成产物与 HEAD 逐字节相同 + 19/31 | **已修 `a79fbf3`** |
| P1 `stale_marker_absent` fail-open | §3.1 复现 3/3 PASS exit 0 | 文件不存在即 FAIL（2 行） | 复现脚本从 exit 0 变 exit 1 | 待做 |
| P2 外部绝对路径门禁 | §3.2 8 条 FAIL 指向 `/home/liuzewen/.agents/…` | vendor 或删除 | `gates_config.json` 内 0 条绝对路径 | 待做 |
| P3 过期 `run-report.json` | §3.3 20/20 vs 19/20 | CI 里重生成；或提交前 `git diff --exit-code` 检查 | 报告与树同版本 | 待做 |
| P4 匿名化二选一 | §3.5 `[preprint]` + author 块 + 占位符 | 按投稿口径定，然后让 G1/G3 可配置 | `check_tmlr_compliance.py` exit 0 或明确豁免 | 待做 |
| P5 `evidence_manifest.json` 刷新 | 20 条 `hash mismatch`（analysis.py、e1_tool_latency.py、main.aux…，均为清单快照之后的已提交改动） | `python3 scripts/build_evidence_manifest.py .` 重生成 | `--verify` exit 0 | 待做（本轮未动，避免连带改动 20 个哈希） |

补充（可测试性）：`run_acceptance_gates.py --selftest` 只覆盖 `file_exists` 的 present/absent 两种，**6 种 check 里 4 种没有反证**；§3.1 这个 bug 正好落在没反证的那 3 种里。

---

## 待办 / 未做

1. **[高] P1** `stale_marker_absent` 改 fail-closed —— 复现脚本已备（`/tmp/fq_effort/gates_repro/`），期望「3/3 PASS exit 0」变「1 PASS 1 FAIL exit 1」。
2. **[高] P2** 8 条外部路径 check：`gates_config.json` 里 grep `/home/liuzewen/.agents` 应为 0 行。
3. **[高] P3** `eval/run-report.json` 重生成并纳入 CI，禁止提交与树不一致的绿报告。
4. **[中] P5** 刷新 `evidence_manifest.json`（会把当前 20 条 hash mismatch 一并消掉，需单独一个 commit 便于回滚）。
5. **[中] P4** 定匿名口径（preprint 还是 TMLR 双盲），再决定 G1/G3 的豁免方式。
6. **[中]** `run_acceptance_gates.py --selftest` 补 `stale_marker_absent`/`hash_matches`/`json_value_equals`/`script_runs` 四种注入反证。
7. **[低]** `scripts/stats.py:54` 与 `analysis.py:52` 的 scipy 依赖可去（2.77×，等价性已用 15 组 (k,n)、最大差 4.44e-16 证明），但会动 `results/stats.json` 的 13 个 ULP 末位 —— 需作者确认后再做。
8. **[低]** `eval/run_cases.py` 的 SP-01 单条占 1.6 s（scipy 导入），与第 7 项同源。
9. **[未做]** `paper/main.tex` 的 12 个未提交改动属于作者在途工作，本轮不触碰（`main.pdf` / `tables/allocation.tex` 同理）。
10. **[未测量]** 真实 LLM 端点相关数字（`h4_real_llm_gx_qwen3_*`）本轮未重跑（需端点与长跑，超出亚分钟/CPU 约束），全部沿用 `results/` 中的记录值。
