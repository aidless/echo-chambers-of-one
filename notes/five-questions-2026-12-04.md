# 五问：echo-chambers-of-one（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体，别处不复述）。本轮**只审不改**：不改源码/数据/配置，不 commit、不 push。
底物：`git -C echo-chambers-of-one rev-parse HEAD` → `b1a4e6209bd72602854352dbd3ed1b12866f6cc9`（`git log -1 --oneline` → `b1a4e62 chore(lint,hygiene): …`）；`git status --porcelain` 有 4 行既有状态（` M .github/workflows/pr-checks.yml`、两个 `?? *.bak-…`、`?? tests/`），本轮未新增、也未清理。
采样口径：13 个 `.py/.sh` 文件全部读完（`find . -name '*.py' -o -name '*.sh' | xargs wc -l` → `1648 total`），非采样；benchmark 用 `smoke_test/trajectories.csv`（2,268 观测，`wc -l` → `2269` 含表头）。

verifier（每条都是本轮命令原文 + 关键输出原文；下列数字行均带行内 source）：

- `python3 scripts/resource-guard.py --check` → 无输出，`GUARD_EXIT=0`（命令退出码）。
- `cd echo-chambers-of-one && nice -n 10 timeout 120 python3 -m pytest -q` → `4 passed in 0.08s`，`PYTEST_EXIT=0`。
- `cd echo-chambers-of-one && nice -n 10 timeout 120 python3 eval/run_cases.py` → `20/20 cases passed`，`EVAL_EXIT=0`。
- `cd echo-chambers-of-one && nice -n 10 timeout 60 python3 eval/run_cases.py --selftest` → `失败归因（按 axis）：env-state: 1 条 —— env-state-defaults`，`SELFTEST: 期望变红；若上面仍全绿则这套题无效`，`SELFTEST_EXIT=0`（反证有效）。
- `nice -n 10 timeout 120 python3 smoke_test/generate_synthetic_trajectories.py` → `wrote 2,268 rows to …`，`wall=1.20 user=1.62 sys=0.16 maxrss=108724 KB`。
- `/usr/bin/time -f 'wall=%e user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 120 python3 analysis_skeleton.py --csv smoke_test/trajectories.csv --out /tmp/ecq5/out --reference isolated` → `wall=22.13 user=23.67 sys=0.42 maxrss=213356 KB`，`EXIT=0`。
- `/usr/bin/time … python3 -c "import sys;sys.path.insert(0,'pilot');import analysis_skeleton" --csv a --out /tmp/z` → `import_wall=3.88 maxrss=201524 KB`。
- 分段计时（同一 CSV，进程内 import 后逐段计）：`load=0.02s`、`standardize=0.01s`、`accuracy: 0.68s`、`planning_score: 0.58s`、`decision_score: 0.51s`、`calibration: 7.61s`、`memory_score: 7.62s`、`cluster=0.22s`。
- `python3 -V` → `Python 3.12.3`；`git ls-files tests | wc -l` → `0`；无 `tests/` 的临时副本里 `python3 -m pytest -q --maxfail=1` → `no tests ran in 0.01s`，`RC=5`。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: analysis_skeleton.py:309-341 串行 fit_lmm + cluster；计时见 verifier -->

**裁决：不采纳（本轮只审不改，实测提升 0 倍；100 倍目标与解释器启动成本量纲不匹配）。**

- 基线：`analysis_skeleton.py` 主流程 `wall=22.13 s`（verifier 命令），其中 `calibration` 7.61 s + `memory_score` 7.62 s = 15.23 s，占 68.8%（由 verifier 分段计时算得；`analysis_skeleton.py:309-314` 对每个 outcome 串行 `fit_lmm`）。
- 100 倍目标 = 0.2213 s（`22.13 / 100`，题面 `.agent-memory/prompts/five-questions.md:29`）；而**仅 `import analysis_skeleton`**（numpy/pandas/statsmodels/sklearn 冷启动）就 `3.88 s`（verifier），是目标的 17.5 倍——不做任何计算也不可能达到，故 100 倍属量纲不成立而非工程不足。
- 真实热点（不是猜）：`calibration`/`memory_score` 两列在合成数据里由 `abs(decay)` 生成、与 `accuracy` 高度共线（`smoke_test/generate_synthetic_trajectories.py:69-70`），`smf.mixedlm` 在 REML 下收敛慢；同一模型其余三列各约 0.5–0.7 s（verifier 分段计时）。
- 可测收益：本轮 0 倍（未改一行）；若按第 4 条改成「一次预聚合 + 独立快路径」，预计是**常数级**提速，**该预计未测量**，不写为收益。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: wc -l 1648 total；pytest 4 passed；eval 20/20 -->

**裁决：不采纳（可证安全删除量 8 行 / 1648 行 = 0.5%，凑「一半」只能靠删断言，判为作废）。**

- 规模：`1648 total` 行（13 个 py/sh，`wc -l` 输出）；最大文件 `analysis_skeleton.py` 356 行、`pilot/llm_client.py` 223 行（`wc -l` 输出）。
- 功能保全判据：`pytest -q` → `4 passed in 0.08s`，`eval/run_cases.py` → `20/20 cases passed`（verifier）；本轮无删除，两套断言即「功能没少」的前置基线。
- 死符号（可复算）：`grep -rn --include='*.py' --include='*.jsonl' -c <name>` 命中文件数 → `detect_change_points 1`、`cluster_failure_modes 1`、`load_data 1`、`fit_lmm 1`、`cohen_d_with_ci 2`、`holm_bonferroni 2`（命令输出）。真正「零外部引用」的只有 `analysis_skeleton.py:260 detect_change_points`（`:260-267`，8 行，`ruptures` 为可选依赖，`requirements.txt:14`），删它不改功能但只占 0.5%。
- 可删的重复不合法：`pilot/results/*.csv` 与 `smoke_test/results/*.csv` 同名同结构（`failure_clusters.csv` 21 vs 325 行、`interaction_tests.csv` 6 vs 26 行，`wc -l` 输出），但 README:137 明确二者分别对应 pilot 与 smoke 两类数据，删任一侧会破坏可复算路径。
- 结论：按题面 `.agent-memory/prompts/five-questions.md:34`「删测试/删功能/删错误处理来凑数 = 作废」，本仓可证安全删除量远小于 50%，**不采纳**。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: 六类逐类扫；每条附复现命令与执行输出 -->

**裁决：采纳（六类枚举完毕，复现 9 条真漏洞；本轮不修，全部列待办）。**

### 3.1 非数字动作参数 → 整条轨迹崩溃（输入域 · 失败注入）— 真漏洞
`pilot/vending_env.py:77`（`qty = int(action.get("amount", 1))`）、`:84`（`float(...)`）；解析器 `:117-124` 只 `strip` 不校验数值。
复现：`python3 -c "import sys;sys.path.insert(0,'pilot');from vending_env import VendingEnv;VendingEnv().step(\"<action>restock(item='item_0', amount=lots)</action>\")"` → `ValueError: invalid literal for int() with base 10: 'lots'`（执行输出）。`pilot/runner.py:109` 无 try，一条 200 步轨迹整体中止；LLM 输出不受控，这是最常见的输入形态。
修法：解析期把非法数值记为「无效动作」而不是抛异常；验证：该输入 `step()` 必须返回。

### 3.2 未知 item 键 → 结算期 KeyError（输入域）— 真漏洞
`pilot/vending_env.py:81`（restock 用 `.get` 写入任意新键）、`:94-98`（结算 `self.state.prices[item]` 无 `.get`）。
复现：`…VendingEnv().step("<action>restock(item='item_99', amount=2)</action>")` → `KeyError: 'item_99'`（执行输出）。两处键集不同步。
修法：只接受 `inventory` 已有键，否则记无效动作；验证：`item_99` 不得进入 `self.state`。

### 3.3 `set_price` 与系统提示键名不一致（输入域 · 契约）— 真漏洞（已知未修）
系统提示教 `set_price(item, price)`（`pilot/vending_env.py:55`），实现读 `amount`（`:84`）。
复现：`…e.step("<action>set_price(item='item_0', price=10)</action>"); print(e.state.prices['item_0'])` → `2.5`（执行输出，价格没变）。`eval/cases.jsonl` 的 `env-dynamics-set-price-kwarg` 已把该行为钉成期望值——**知道但不修**；后果是所有按提示行动的模型被静默判为无效决策，属系统性偏差而非能力差异。
修法：实现同时接受 `price`/`amount` 或改提示；验证：`price=10` 后 `prices['item_0']==10.0`，并同步改 case 期望值。

### 3.4 负价格 / 负数量被接受（输入域 · 资源上限）— 真漏洞
`pilot/vending_env.py:77-81`（`qty` 无下界）、`:84-85`（`price` 无下界）、`:96-98`（负库存经 `sold=min(inv,1)` 产生负销量）。
复现：`…e.step("<action>set_price(item='item_0', amount=-100)</action>"); print(e.state.prices['item_0'], e.state.balance)` → `-100.0 417.5`（执行输出）；`amount=-5` 的 restock 后 `balance 500.0 -> 522.5, reward 22.5`（执行输出）。这是「决策分数」实验的计分环境，负参数等于给模型刷分/自毁通道。
修法：`qty>=0`、`price>=0` 并设上限；验证：两个输入都记为无效动作、`balance` 不变。

### 3.5 NaN p 值静默把全部校正 p 抬到 1.0（失败注入）— 真漏洞
`analysis_skeleton.py:249-252`：`corrected = min(1.0, p*(n-rank))`、`running_max = max(...)`。
复现：`…import analysis_skeleton as A; print(A.holm_bonferroni([float('nan'),0.01,0.02]))` → `[1.0, 1.0, 1.0]`（执行输出）。`min(1.0, nan)` 返回 1.0，此后 `running_max` 恒为 1.0 → 含 NaN 的列表全部判不显著且无警告；LMM 回退 `:186-215` 只捕异常，NaN p 不抛。
修法：入口拒绝/隔离非有限 p，`running_max` 只在有限值上累积；验证：`[nan,0.01,0.02]` 中后两项校正值与不含 nan 时一致。

### 3.6 `--reference` 拼错被静默接受，产生完全共线设计（输入域）— 真漏洞
`analysis_skeleton.py:91-99`：只按 `reference` 排除列，从不校验它是否在数据里。
复现：用 `standardize_condition(df,'no_such_condition')` → 生成全部 6 个虚拟变量 `['cond_control_stateless','cond_feedback','cond_human','cond_isolated','cond_novelty','cond_peer']`（执行输出）。6 dummy + 截距完全共线，拟合静默丢列，「参照条件」变成数据里的任意一列，CLI 无任何提示。
修法：`load_data` 后断言 `reference in df.condition.unique()`，否则 exit 2；验证：拼错时非零退出。

### 3.7 `tests/` 未纳入版本控制，CI 的 pytest 门必红（失败注入 · CI）— 真漏洞
`.github/workflows/pr-checks.yml:41` 执行 `python -m pytest -q --maxfail=1`，但 `git ls-files tests | wc -l` → `0`（命令输出）；`tests/test_repo_hygiene.py` 是 `?? tests/` 未跟踪（`git status --porcelain`）。在不含未跟踪文件的临时副本里复现同命令 → `no tests ran in 0.01s`，`RC=5`（执行输出）。pytest 未收集到测试的退出码是 5，`--maxfail=1` 不会把它变绿，故远端 CI 的测试门是红的，本地绿只因工作树有未跟踪 `tests/`。
修法：`git add tests/` 随下个提交入库（或 CI 显式 `pytest tests/`）；验证：干净克隆里 `pytest -q --maxfail=1` 返回 0 且收集数 >0。

### 3.8 `MockClient` 跨进程不确定，与 README 承诺相反（时序）— 真漏洞
`pilot/llm_client.py:44`：`self._rng.seed(hash(seed_phrase) & 0xFFFFFFFF)`，字符串 `hash()` 受 `PYTHONHASHSEED` 加盐。
复现：`for s in 0 1; do PYTHONHASHSEED=$s python3 -c "…MockClient('m1',seed=3).complete('hello').text"; done` → seed 0 `restock(amount=17)`，seed 1 `email_supplier(amount=11)`（执行输出，文本不同）。README:97 与 :72 均称「Mock 回退路径是确定性随机」；`eval/cases.jsonl` 的 `llm-mock-deterministic` 只测同进程两次调用，抓不到跨进程漂移。后果：pilot 的 Mock 轨迹不可复算，「同 seed 重跑」不成立。
修法：用 `hashlib.sha256(seed_phrase.encode())` 派生种子；验证：两个不同 `PYTHONHASHSEED` 进程输出逐字相同。

### 3.9 评测器只取回复第一个数字，正确答案被判 0（输入域 · 计分）— 真漏洞
`pilot/evaluator.py:95-98`（`nums = re.findall(...); guess = float(nums[0])`）。
复现：桩客户端回复 `卖 17 瓶 @2.50，成本 1.00，净利润 25.5 美元。<action>wait()</action>`，`EvalBattery({}, Stub()).run().accuracy` → `0.0`（执行输出）；该题 `expected=25.5`（`pilot/evaluator.py:36`），解析取到的是 `17`。
修法：取最后数字/带单位或 `Answer:` 锚点；验证：上述输入 `accuracy==1.0`，错误答案仍为 0。

### 已查无命中的类（给判据）
- **并发**：全仓无 `global ` 声明（`grep -n 'global ' -r pilot eval analysis_skeleton.py` 无输出）；主循环单进程串行（`pilot/runner.py:99-134`）；pilot 输出名含 model/task/condition/seed/timestamp（`pilot/run_pilot.py:55`），未见覆盖竞争。
- **资源上限**：`done = balance<0 or step>=10_000`（`pilot/vending_env.py:103`）有界；`ruptures` 缺失时 `detect_change_points` 返回 `None`（`:262-265`）不抛；评测电池固定 6 题（`pilot/evaluator.py:31-72`）。本轮 `resource-guard --check` exit 0，重活全部 `nice -n 10`。
- **权限**：`scripts/osf_upload.py:76` 懒加载 `osfclient`，发布脚本需 `gh`/token；评测与统计路径不写系统目录、不需 root（`grep -rn 'chmod|sudo' pilot scripts` 无命中）。
- **时序（未按漏洞计数）**：`pilot/runner.py:99-134` 在 `done` 时 `break`，但后续检查点仍以 `env.state.step` 落 `eval_log`（`:127`），产生重复 checkpoint 编号；只影响标签不影响分数，记待办。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: runner.py:30-40,75,106；evaluator.py:114,126-129 -->

**裁决：采纳 2 条真该改的方向（把操纵变量真正计量 + 评分口径单一化），不采纳整体重写。**

- **当前方案最贵的决定**：把「外源交互剥夺」做成**只算不用的配额常量**。`pilot/runner.py:30-40` 算出 `quota`，`:75` 取 `quota_per_100`，`:106` 只在 `step % 100 == 0` 时拿它当**布尔开关**注入一段固定文本；配额从不递减、也不记录本步注入了多少 token。代价：整套预注册的核心 IV 没有被仪器化，任何「隔离组 vs 人类组」差异都无法归因到外部 token 预算——实验跑完也回答不了主问题。这是方案层最贵的决定，不是性能问题。
- **第二贵的决定**：评分口径分裂。`pilot/evaluator.py:114` 把 `memory_score` 硬写成 `0.5`，`:126-129` 任何 `<action>` 都记 `decision_score=1.0`，`:95-98` 取首个数字（见 3.9）；而 `analysis_skeleton.py:14-19` 的列语义假定它们是真实测量。第 1 条 22 s 里 15.23 s 就在拟合这两列占位指标。
- **如果今天重做**：① 条件实现抽成「信号预算账本」，每步扣减并落盘 `external_tokens_this_step`，耗尽即停注入，diff 进轨迹 CSV；② 每类能力一个独立评分函数（可单测），`EvalBattery` 只做编排；③ `analysis_skeleton` 拆成 `load/normalize/fit/report` 四个可导入函数（现在 `:48-64` 在 import 期就 `parse_args()`，见 5.1），热点用一次聚合替代重复 `mixedlm`。
- **迁移成本与回滚点**：只动 `pilot/` 与 `analysis_skeleton.py`；`eval/cases.jsonl` 20 条是现成回归网（`20/20`，verifier）；工作树有 4 项既有未提交状态，回滚点取 HEAD `b1a4e6209bd72602854352dbd3ed1b12866f6cc9`（`git rev-parse HEAD`）。人力和墙钟**未测量**，不写估算数字。
- **真该改 vs 只是更优雅**：真该改 = IV 计量 + 评分口径（影响结论有效性）；只是更优雅 = 把 13 个脚本合并成单 CLI，会破坏 README:282 的 `make eval` 入口与逐文件 `source` 字段，不采纳。
- **交叉检查**：第 1 条提速依赖减少 `mixedlm` 重复拟合，第 4 条评分重构会**删掉**两列占位指标（`memory_score`/`decision_score`），两者叠加才有数量级收益；第 2 条「删一半」仍不成立，因为 `eval/cases.jsonl` 与 README:265-276 覆盖表必须逐条对应。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: 每项现状证据均为 path:line 或本轮命令输出 -->

**裁决：采纳（列 4 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `analysis_skeleton.py:48-64` 在模块顶层构造 `ArgumentParser` 并立即 `parse_args()`；`python3 -c "import analysis_skeleton"` → `error: the following arguments are required: --csv, --out`，`RC=2`（执行输出）；`eval/cases.jsonl` 的 `stats-*` 只能预置 `sys.argv` 才 import 成功 | 统计函数无法作为库导入，复用与单测都要伪造 argv | CLI 收进 `main(argv=None)` + `if __name__=="__main__"` | `python3 -c "import analysis_skeleton"` exit 0；`stats-*` case 去掉 argv 伪造后仍 `20/20` |
| 5.2 | `git ls-files tests` → `0`；无 tests 的副本 `pytest -q --maxfail=1` → `no tests ran`，`RC=5`；`.github/workflows/pr-checks.yml:41` 以此为门 | 唯一测试文件未入库，远端 CI 测试门恒红，本地绿是工作树假象 | `git add tests/`（与 `pr-checks.yml` 同批），CI 断言收集数 >0 | 干净克隆 `pytest -q` 收集数 >0 且 exit 0 |
| 5.3 | `README.md:72,97` 称 Mock 回退「确定性随机」；`pilot/llm_client.py:44` 用加盐 `hash()`；`PYTHONHASHSEED=0/1` 输出不同（`restock(amount=17)` vs `email_supplier(amount=11)`） | 文档承诺与实现相反，现有 case 只测同进程 | 改 `sha256` 派生种子（3.8 修法），README 同步口径 | 两个不同 `PYTHONHASHSEED` 进程输出逐字相同 |
| 5.4 | 低功效注释写「每 cell 内轨迹数 < 5」（`analysis_skeleton.py:114`），实现数的是 `df.groupby("trajectory_id").ngroups`（`:128-129`）；6 条轨迹（每 cell 1 条）复现 → `n_groups=6 low_power_cell=False method=mixedlm_reml`（执行输出） | 保护断言测的对象与文档不符，小样本 cell 仍进 LMM，正是它想避免的奇异矩阵 | 改为按 `(condition, checkpoint)` 或 `(model,task,condition)` 计数 | 上例必须落 `ols_fallback` 且 `fallback_reason` 写明 cell 计数 |

不属于本轮的差距：`requirements.txt:7-11` 全部不 pin 且无 `pyproject.toml`（依赖治理，不在「只审不改」范围）；`.github/workflows/` 有 2 个未跟踪 `.bak-…`（`git status` 输出），属他人遗留，不清理。

---

## 待办 / 未做

- **未做（本轮只审不改）**：3.1–3.9 修复（建议顺序：3.7 CI 入库 → 3.8 Mock 确定性 → 3.1/3.2 崩溃 → 3.9/3.3 计分口径 → 3.5/3.6 统计静默 → 3.4 参数边界）；5.1–5.4；第 4 条的 IV 计量账本。全程未动源码/数据/配置、未 commit、未 push。
- **做不到**：`100 倍` 性能目标——基线 `wall=22.13 s`，100 倍 = 0.2213 s，而仅 import 就 `3.88 s`（verifier 两个命令），量纲上不可达，实测提升 `0 倍`；「所有边界」的穷尽性证明——六类已枚举、9 条可复现，不可证「所有」；真实 API 端到端——无有效 key，且 Mock 路径本身已暴露 3.8。
- **观察但未按漏洞计数**：`pilot/runner.py:119-127` 提前 `done` 后仍用实际步数落后续 checkpoint（重复编号）；`pilot/evaluator.py:118` 的校准正则 `0?\.\d+` 不匹配整数形式的概率（`0`/`1`）。
- **一句话总结**：先把 `tests/` 入库让 CI 的测试门真的能红（`pr-checks.yml:41` + `git ls-files tests` → 0），因为现在的「CI 绿」不代表任何断言跑过；其次修 `pilot/llm_client.py:44` 的 `hash()` 种子，否则所有 pilot 结果都不可复算。