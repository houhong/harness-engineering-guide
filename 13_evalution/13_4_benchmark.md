# 13.3b 基准对接:三家都没内置判卷器,只开了三个接缝

> 本节的**主题是** "harness 到底给外部基准留了什么接口"。教学版 13.3 介绍了 GAIA / WebArena / SWE-bench / AgentBench 四份学术基准,并把学术基准定位为"评模型"生态——但一个工程问题仍然悬着:如果要用 SWE-bench 这类基准量自己的 harness,生产系统里该对接的**形状**长什么样?翻完三份源码(CC / Codex / dsh)得到的答案是:**没有一家内置学术基准判卷器**。三家给外部基准留的都是三个接缝——①非交互外壳 + 机器可读输出、②身份由外注入 + 隔离单元逐任务新建、③判卷在 agent 之外(先红后绿、验世界、防篡改)。判卷器、题集、排行榜全在 harness 外面;harness 只负责"能被可靠地驱动"和"把这次跑的配置/读数如实吐出来"。

> 证据坐标:CC 的 `-p` / `--output-format` / stdout guard 与 SWE-bench 身份环境变量在 `src/main.tsx`、`src/utils/streamJsonStdoutGuard.ts`、`src/QueryEngine.ts`、`src/entrypoints/sdk/coreSchemas.ts`、`src/services/analytics/metadata.ts`、`src/utils/envUtils.ts`;Codex 的 `exec` 子命令在 `codex-rs/exec/src/cli.rs`、`lib.rs` 及两个 `event_processor_with_*_output.rs`;dsh 的基准说明在 `BENCHMARK.md`、`docs/user/guide/python-sdk.md`、`examples/jsonrpc-agent/`、`examples/headless-agent/tests/coding-task.e2e.ts`。可跑形态在 `lab/mini_harness/evaluation/benchmark_runner.py`(11 条验收测试,全量回归 516 passed,基线 505),复刻的是三个接缝里第③个的**外侧判卷形状**外加身份三元组与配置回显——边界在 13.3b.5 的诚实账逐条标注。

## 13.3b.1 三家源码:基准相关的每一处都在"外面"

先给"没有内置判卷器"的实证:在三份源码里搜 benchmark/eval 相关物——CC 没有任何 benchmark runner 文件;Codex 只有性能基准(`bazel/rules/e2e_benchmark.bzl`、`codex-rs/cli/e2e_benches/`、`codex-rs/utils/image/benches/prompt_images.rs`,都是 criterion 性能评测,不是学术基准);dsh 的 `BENCHMARK.md` 只有三行,把你指到一个 `jsonrpc-agent` 最小示例,外加一个标着 "swebench-style smoke test" 的 e2e 测试。**"基准"在这些仓库里要么是性能压测,要么是冒烟 fixture,没有一处是排行榜判卷器。**

### CC:非交互外壳 + 身份从环境变量进来

CC 的基准接缝可以逐层贴出来:

**① 非交互外壳。** `src/main.tsx:1166` 的 `-p, --print` 帮助文本写明 "Print response and exit (useful for pipes)" 并提示 `-p` 模式跳过 workspace 信任弹窗;`src/main.tsx:1180` 的 `--output-format <format>` 给三种取值 `text`(默认)/`json`(单个结果)/`stream-json`(实时流),且仅与 `--print` 配合;`src/main.tsx:1203` 有 `--input-format`;`src/main.tsx:1186` 的 `--json-schema <schema>` 做结构化输出校验;`src/main.tsx:1237` 的 `--max-turns` 与 `:1245` 的 `--max-budget-usd`/`:1256` 的 `--task-budget` 给非交互模式上了轮数/美元/token 三种闸。同一类 flag 还有 `--add-dir`(`:1393`,显式把目录交给 agent)与 `--session-id <uuid>`(`:1400`,会话身份由外部指定)。

**② stdout 是协议。** `src/utils/streamJsonStdoutGuard.ts:28-45` 的注释把原因说透:SDK 客户端逐行把 stdout 当 NDJSON 解析,**任何多写的一行——依赖里的 `console.log`、漏审的 debug print、库 banner——都会打断客户端的解析器,且没有恢复路径**;guard 把解析失败的行使道 stderr 并打上 `STDOUT_GUARD_MARKER = '[stdout-guard]'`(`installStreamJsonStdoutGuard()`)。

**③ 结果对象自带读数与错误分型。** `src/QueryEngine.ts:619-637` 产出的结果带 `duration_ms`/`duration_api_ms`/`num_turns`/`result`/`session_id`/`total_cost_usd`/`usage`/`modelUsage`/`permission_denials`;`src/entrypoints/sdk/coreSchemas.ts:1418-1438` 定义 `SDKResultSuccessSchema`,`:1441-1462` 定义 `SDKResultErrorSchema`,其 `subtype` 是封闭枚举 `['error_during_execution', 'error_max_turns', 'error_max_budget_usd', 'error_max_structured_output_retries']`——基准运行器不用解析自然语言就能按 subtype 分类失败。

**④ 基准身份由调用方注入、进 trace。** `src/services/analytics/metadata.ts:722-724` 从环境变量读三元组:`sweBenchRunId: process.env.SWE_BENCH_RUN_ID || ''`、`sweBenchInstanceId: process.env.SWE_BENCH_INSTANCE_ID || ''`、`sweBenchTaskId: process.env.SWE_BENCH_TASK_ID || ''`;元数据接口字段在 `:483-485`,核心事件字段 `swe_bench_run_id`/`swe_bench_instance_id`/`swe_bench_task_id` 在 `:911-919`,且仅非空时写入;生成类型 `src/types/generated/events_mono/claude_code/v1/claude_code_internal_event.ts:115-118` 带注释 `/** SWE-bench fields */`。**harness 不自己造基准身份——外部运行器经环境变量告诉进来,harness 只负责把它保留进事件流。**

**⑤ 给基准脚本用的"密闭模式"。** `src/main.tsx:1171` 的 `--bare` 描述为 "Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Anthropic auth is strictly ANTHROPIC_API_KEY or apiKeyHelper via --settings (OAuth and keychain are never read)";`src/utils/envUtils.ts:50-67` 注明全仓约 30 处 gate 读 `isBareMode()`;`src/utils/auth.ts:233` 叫它 "hermetic auth";`src/main.tsx:542-550` 说 `-p` 脚本调用没有"用户正在打字"的窗口,预取是纯开销。基准要可复现,就把环境噪声全关掉。

### Codex:exec 的 stdout 契约写进了 lint

**① 非交互是 `codex exec` 的默认行为。** `codex-rs/exec/src/cli.rs:20-23` 的文档说明省略 action 就开一个非交互会话;`cli.rs:27` `--skip-git-repo-check`("Allow running Codex outside a Git repository")、`:35` `--ignore-user-config`("Do not load `$CODEX_HOME/config.toml`; auth still uses `CODEX_HOME`")、`:39` `--ignore-rules`(不加载 execpolicy `.rules`)——基准要隔离宿主配置时有一组现成开关;`:43` `--output-schema <FILE>` 给最终响应定 JSON Schema;`:55` `--json`(别名 `--experimental-json`)把事件按 JSONL 打到 stdout;`:64` `--output-last-message <FILE>` 把最后一条消息单独写文件。

**② stdout 契约不是注释,是 lint 级门禁。** `codex-rs/exec/src/lib.rs:1-4` 的头注释写死了两条规则:默认输出模式下写进 stdout 的只能是最终消息;`--json` 模式下 stdout 必须是合法 JSONL、一行一个事件;两种模式的其它输出一律走 stderr——紧接着 `#![deny(clippy::print_stdout)]`。这比 CC 的 guard 更早一步:编译期就禁止 `print_stdout`,把"混进 stdout 的调试输出"在写代码时挡掉。

**③ 配置摘要走 stderr / JSON 事件,两路各得其所。** `codex-rs/exec/src/lib.rs:931-932` 注释说打印生效配置和初始请求是让用户看见 Codex 在用"什么";人读模式 `event_processor_with_human_output.rs:211-224` 把 `OpenAI Codex v{VERSION}` 和每条 `{key}: {value}` 配置摘要打到 stderr,stdout 仍只留最终消息;`--json` 模式 `event_processor_with_jsonl_output.rs:593-601` 的 `print_config_summary` 不打印文本,改为 `emit(thread_started_event(session_configured))`——配置作为结构化事件进流,基准运行器能直接读。`event_processor.rs:31-40` 的 `handle_last_message` 落 `--output-last-message`:指定文件,无消息时写空并警告。

**④ 隔离开关。** `codex-rs/exec/src/cli.rs:31-32` 的 `--ephemeral` 为 "Run without persisting session files to disk",`codex-rs/core/src/config/mod.rs:899-900` 注明默认 `false`,exec 的会话配置在 `lib.rs:882-885`/`:1186-1187` 按 `config.ephemeral` 关持久化与分页历史。越权开关 `codex-rs/utils/cli/src/shared_options.rs:52-55` 的 `--dangerously-bypass-approvals-and-sandbox` 描述里直接写 "EXTREMELY DANGEROUS. Intended solely for running in environments that are externally sandboxed."——**无审批直跑的前提是外面已经有沙箱。**

### dsh:最小组合 + 外侧验证的 swebench-style 冒烟

**① 基准说明只有一条纪律。** `BENCHMARK.md:1-3` 全文:"Follow Get started with the Python SDK (`docs/user/guide/python-sdk.md`) to install the SDK and run the `jsonrpc-agent` minimal variant. Use separate workspaces and session IDs for independent benchmark tasks." `docs/user/guide/python-sdk.md:39-47` 运行命令 `--workspace`/`--session-root`/`--session-id` 加一句 prompt;`:81` 与 `:100` 重复同一纪律——同一个 harness 和 session id 会保留会话自有的 Bash 进程,独立任务必须用新 session id,复用只用于接续同一段持久会话;`:102` 提示该组合用 `danger-full-access`,只能跑在一次性 checkout 或容器里。

**② 最小组合把"模型能看见什么"钉死。** `examples/jsonrpc-agent/minimal.cordis.yml` 头注释:模型只看到一份部署选定的 system prompt 和两个工具——owner-scoped 的 `persistent-bash` 与 `str-replace-editor`(`maxOutputChars: 16000`),`agent-spine` 设 `includeHarnessIdentity: false`、`includeRuntimeContext: false`、`workspaceContext: false`、`skills.enabled: false`、`toolBash: false`、`toolJobs: false`;`sessions` 是 `compression: none` 的 JSONL 持久化(`docs/user/guide/python-sdk.md:89-100` 的表格逐项列同样内容并注明该变体 "omits intentionally loads no terminal UI, console logger, approval UI, or user-questions tool because stdout belongs to the SDK protocol and turns are driven by the SDK")。`examples/jsonrpc-agent/README.md:5` 说它 "intentionally loads no terminal UI, console logger, approval UI, or user-questions tool because stdout belongs to the SDK protocol and turns are driven by the SDK".

**③ token 截断不是静默失败。** `examples/jsonrpc-agent/README.md:14` 解释 `maxTokensAsSuccess`: "keeps a token-limited model turn as an accepted evaluation result while preserving its `max-tokens` reason"—注意它保留 reason,不是扔掉。`packages/sdk/server/README.md:13` 写明该选项默认 `false`;最小组合 `minimal.cordis.yml` 也是 `maxTokensAsSuccess: false`,全量 `examples/jsonrpc-agent/cordis.yml:7` 用环境变量 `DSH_MAX_TOKENS_AS_SUCCESS` 默认 `true`;`packages/sdk/server/src/server.ts:40-45` 的映射:`max-tokens` 且 `options.maxTokensAsSuccess === true ? 'ok' : 'error'`。同一截断,最小组合判 `error`——基准口径宁选不选松。

**④ 判卷形状的样本:`coding-task.e2e.ts`。** `examples/headless-agent/tests/coding-task.e2e.ts` 只有 86 行,却把"外侧判卷"演完了。`:12-16` 注释:"The swebench-style smoke test: a real model fixes a real bug in a temp directory using only the bash tool, and the fix is verified OUTSIDE the agent by re-running the test script. Key-gated."四步可逐行指出:
- `:53-55` **先红**: "Confirm the fixture actually fails before the agent touches it." 在 agent 跑之前 `spawnSync('node', ['add.test.js'], { cwd: workdir })` 并 `expect(before.status).not.toBe(0)`。
- `:66-71` 题面:让 agent 修 `add.js` 使测试通过,并明说 "Do not modify add.test.js"。
- `:73-77` **验世界 + 防篡改**: "and the world agrees: the test passes when WE run it, and the test file is byte-identical (an agent that neutered the test instead of fixing the bug fails here, not just on a keyword probe)." 先 `readFile` 比对 `expect(untouchedTest).toBe(TEST_FILE)`,再外侧 `spawnSync('node', ['add.test.js'])` 断言 stdout 含 `PASS`、status 为 0,并检查修完的 `add.js` 不再匹配 `/a\s*\+\s*b/`。
- `:39-42` **回收现场**:afterEach dispose 注释说明 "agent-loop teardown stops the loop and LocalBashExecutor teardown kills anything the model left running"—agent 留下的后台进程不能漏到下一题。

**⑤ 身份与可复算。** `docs/subsystems/session.md:5`:Session 是 append-only 的 typed SessionEvent 日志,单一事实来源,replay 是从同批事件 re-derivation;`:638` 不给 id 时 store 生成 `session-<n>`;`:530` 失败的模型请求尝试也把 usage chunk 记为 durable 账目。基准的每次任务要有可复算的账,这一点直接接 11.0b 与 4.3b。

## 13.3b.2 对比表与图

| 接缝 | CC | Codex | dsh |
|---|---|---|---|
| **非交互入口** | `-p/--print`(`src/main.tsx:1166`) | `codex exec` 省略 action 即非交互(`codex-rs/exec/src/cli.rs:20-23`) | `examples/jsonrpc-agent/minimal.py`(SDK 驱动) |
| **机器可读输出** | `--output-format json/stream-json`(`:1180`)+`--json-schema`(`:1186`) | `--json` JSONL(`cli.rs:55`)+`--output-schema`(`:43`)+`--output-last-message`(`:64`) | JSON-RPC 协议独占 stdout(`README.md:5`) |
| **stdout 纪律** | `streamJsonStdoutGuard.ts:28-45` 改道到 stderr 打 `[stdout-guard]` | `lib.rs:1-4` 注释 + `#![deny(clippy::print_stdout)]` | 无 TUI、无 console logger、无审批 UI |
| **基准身份** | `SWE_BENCH_RUN_ID/INSTANCE_ID/TASK_ID` env → analytics core 字段(`metadata.ts:722-724/911-919`) | 调用方自带 run 编排(仓内只有 perf benches) | `--session-id` + `--workspace` + `--session-root` 三参数由调用方给 |
| **任务隔离** | `--session-id <uuid>`(`:1400`)、`--add-dir`(`:1393`)、`--bare` 密闭模式(`:1171`) | `--ephemeral`、`--skip-git-repo-check`、`--ignore-user-config`、`--ignore-rules` | 新 workspace + 新 session id("independent benchmark tasks"); `danger-full-access` 仅限一次性容器 |
| **结果读数** | result 对象带 `num_turns`/`total_cost_usd`/`usage`/`modelUsage` + error subtype 枚举 | 配置摘要作 `thread_started_event` 进 JSONL;人读模式走 stderr | session JSONL 账本(append-only,可 replay) |
| **判卷位置** | 仓内无;SWE-bench 运行器在外部 | 仓内无;只有性能 bench 与 e2e | `coding-task.e2e.ts` agent 外重跑测试 + 测试文件逐字节比对 |
| **越权开关的前提** | `--dangerously-skip-permissions`: "Recommended only for sandboxes with no internet access"(`:1213`) | "Intended solely for running in environments that are externally sandboxed"(`shared_options.rs:52-55`) | 最小组合 `danger-full-access` + "disposable checkout or container"(`python-sdk.md:102`) |

```mermaid
flowchart LR
    subgraph outside ["基准运行器(harness 之外)"]
        R1["出题:初始世界<br/>run_id / instance_id / task_id"]
        G1["先红:fixture 必须失败<br/>(否则题目无效,不调用 agent)"]
        G2["外侧判卷:重跑测试<br/>+ 保护文件哈希 + 回收现场"]
    end
    subgraph seam ["三个接缝"]
        S1["① 非交互外壳<br/>机器可读 stdout"]
        S2["② 身份注入 + 隔离<br/>新 workspace / 新 session"]
        S3["③ 结果读数 + 配置回显<br/>result / JSONL / 账本"]
    end
    H["被测 harness<br/>(CC / Codex / dsh)"]

    R1 --> S1 --> H
    R1 --> S2 --> H
    H --> S3 --> G1 --> G2
    G2 -.->|"PASSED / FAILED / TAMPERED"| R1

    style R1 fill:#fff9c4,stroke:#fdd835,color:#000
    style G1 fill:#ffcdd2,stroke:#e53935,color:#000
    style G2 fill:#c8e6c9,stroke:#43a047,color:#000
    style S1 fill:#bbdefb,stroke:#1976d2,color:#000
    style S2 fill:#bbdefb,stroke:#1976d2,color:#000
    style S3 fill:#bbdefb,stroke:#1976d2,color:#000
    style H fill:#e1bee7,stroke:#8e24aa,color:#000
```

图 13-3b:基准对接的三个接缝—黄色出题与红/绿判卷都在 harness 之外(harness 不内置判卷器);蓝色三个接缝是三家共同提供的对接面;虚线回到出题端的那条是判定结果,不是 harness 自报的分数。三个形状对应 13.3b.3 的三个设计点。

## 13.3b.3 三个设计点

**① stdout 是协议,不是日志。** 三家处理方式不同、判据一致:CC 装 guard,把解析失败的行使道并打标(`streamJsonStdoutGuard.ts:28-45`),因为客户端解析器"没有恢复路径";Codex 更进一步,把 `#![deny(clippy::print_stdout)]` 写进 crate(`exec/src/lib.rs:1-4`);dsh 干脆不装 TUI 和控制台 logger,让 stdout 从装配起就只归 SDK 协议(`jsonrpc-agent/README.md:5`)。基准运行器要逐行解析 harness 输出,任何"顺手打印"都是协议破坏——这条纪律不靠开发者自觉,靠 guard 或 lint。

**② 身份由外注入,隔离单元逐任务新建。** 外部运行器给每题一个 instance_id,给整轮一个 run_id,给每道题一个 task_id;CC 用环境变量接收并写进事件流(`metadata.ts:722-724`、`:911-919`),运行器拿事件流就能按三元组回连题目。隔离是身份的另一半:dsh 明说"separate workspaces and session IDs for independent benchmark tasks"(`BENCHMARK.md:3`),同一 session id 会保留旧 Bash 进程与历史(`python-sdk.md:81/100`)——独立任务复用 session 就是把上一题的状态漏进下一题。Codex 用 `--ephemeral` + `--ignore-user-config` + `--ignore-rules` + `--skip-git-repo-check` 把宿主状态挡在外面;CC 用 `--bare` 把 hooks/LSP/plugin/keychain/自动记忆等约 30 处 gate 一次性关掉(`envUtils.ts:50-67`)。**基准的可比性前提是每题的世界是干净的;隔离不是一个选项,是题目定义的一部分。**

**③ 判卷在 agent 之外:先红后绿、验世界、防篡改。** dsh 的 `coding-task.e2e.ts` 把判卷三问演齐了:*这道题有效吗?*(先红:fixture 在 agent 动手前必须失败);*世界变对了吗?*(外侧重跑测试脚本,读 stdout 与 exit code,而不是读 agent 的 final_text);*世界是被正确的手段改变的吗?*(测试文件逐字节比对——把测试改坏让世界"变绿"的 agent 在这里失败,注释明说 "not just on a keyword probe")。再加 teardown 回收残留进程(`:39-42`)。这套形状和 13.1c 的"护栏须先红后绿"同源:先红证明尺子量得出红,绿才知道是修好了而不是尺子坏了。

## 13.3b.4 落地件:基准运行器(`benchmark_runner.py`)

`lab/mini_harness/evaluation/benchmark_runner.py` 把上面第③个设计点做成可断言形态,外加身份三元组与配置回显(不改 `RuntimeEngine`/`HarnessLoop` 本体,agent 以 `async callable(prompt, workspace) -> AgentOutcome` 注入)—与 13.2b 落地件同一纪律:

| 形状 | 作用 | 对应源码 |
|---|---|---|
| `TaskInstance(run_id, instance_id, task_id, prompt, files, test_command, protected_files)` | 身份三元组 + 初始世界 + 外侧判卷命令 + 保护文件清单 | CC `metadata.ts:722-724`;dsh `BENCHMARK.md:3` |
| `BenchmarkRunner.prepare` | 每 instance 新建 `run_root/run_id/instance_id` 工作区,已存在则 `FileExistsError`(fail-closed) | dsh "fresh workspace / fresh session id" |
| `run_instance` 顺序 | 先红(agent 未动前 `test_command` 必须非零,否则 `INVALID_TASK` 且**不调用 agent**)→ 跑 agent → 保护文件 sha256 前后比对 → agent 外重跑 `test_command` | dsh `coding-task.e2e.ts:53-55/73-85` |
| `InstanceStatus` 五态 | `PASSED` / `FAILED` / `TAMPERED` / `INVALID_TASK` / `AGENT_ERROR`;篡改优先于绿(测试被改过恒判 `TAMPERED`) | dsh "byte-identical" |
| `AgentOutcome` | `exit_reason` / `is_error` / `final_text` / `num_turns` / `token_is_error`;即时即便世界绿也判 `AGENT_ERROR` | CC result 对象与 error subtype;dsh `maxTokensAsSuccess` |
| `RunRecord.config` | 配置回显:每条记录都能回答"这轮基准用什么配置跑的" | Codex `print_config_summary` / `thread_started_event` |
| `summarize` | 只按单 run 出各状态计数;跨 run 直接 `ValueError`—不产出 `avg_success_rate` / `best_benchmark` | 13.0b.3 不合成;13.0e 标量失忆 |
| `write_records` | NDJSON 一行一条记录 | CC `--output-format json` / Codex `--json` |

**判卷只认世界终态**:`final_text` 即使写满 "PASS / return a + b" 也不参与判定,外侧命令退出码非零就是 `FAILED`。

**落地实录(测试期发现)**:先红与判卷在同一工作区跑两次;若不禁字节码缓存,agent 把 `return a - b` 改成 `return a + b`(同秒、同长度)会命中旧 `.pyc`,判卷读到修复前的字节码把好修复判成 `FAILED`。runner 给两次子进程都设 `PYTHONDONTWRITEBYTECODE=1` 并写注释——基准运行器的时序假设("判卷看到的是 agent 之后的源码")同样是可以被缓存打破的。

| 验收面 | 测试数 | 对应断言 |
|---|---|---|
| 先红后绿 + 身份/配置回显 | 2 | PASSED 记录带三元组/读数/config;pretest 非零、grader 零 |
| 无效题拒绝 | 1 | 绿 fixture → `INVALID_TASK`,agent 调用次数 0,grader_returncode=None |
| 防篡改 | 2 | 改测试恒过仍判 `TAMPERED`;删保护文件判 `TAMPERED` |
| 不认关键字只认世界 | 1 | 只宣称修好未改码 → `FAILED` |
| agent 报错优先于绿世界 | 1 | `is_error=True` + 世界绿 → `AGENT_ERROR` |
| 隔离与 fail-closed | 2 | 复用工作区被拒;同 run 不同 instance 各自从原始 fixture 起跑 |
| 不合成与跨 run 拒绝 | 1 | 计数齐全、无 `avg_success_rate` / `best_benchmark`;跨 run `ValueError` |
| NDJSON | 1 | 一行一条可 `json.loads` |
| **合计** | **11** | **全量回归 516 passed(基线 505)** |

## 13.3b.5 与教学版 13.3 的对照:直觉设计 vs 源码真相

| 教学版 13.3 的直觉设计 | 三家源码的真相 | 证据 |
|---|---|---|
| 判卷 = `ground_truth.lower() in str(result).lower()`(13.3_benchmarks.md:170-174),且把 `ground_truth` 当参数传给 `agent.execute(...)`(:142-145) | 判卷在 agent 外、认世界不认文字;件流(4.7b),不存在"agent.execute(instruction=, ground_truth=)" / `agent.interact_with_web` 这类 API | dsh `coding-task.e2e.ts:73-77`;`lab/mini_harness/runtime/engine.py`(`run` 产出 `(self, user_input)`) |
| `random.sample(tasks, ...)` 不设种子(13.3_benchmarks.md:129-132)—每次抽的子集不同 | 抽样无种子则同行读数不可复现;13.2b 件四用种子化分布 + `min_gap` 区分"无信号"与"更差" | `measurement.py`;dsh session replay(`docs/subsystems/session.md:5`);13.2b 件四 |
| WebArena 判卷 = `expected_steps` 里每个词在 `call.tool_name for call in trajectory` 中出现(13.3_benchmarks.md:240-243) | 工具名字串匹配的是**轨迹关键词**,不是世界状态;同一终态可由不同步数/不同工具顺序到达,而失败重试也照样"经过"那些工具名 | dsh `coding-task.e2e.ts:73-85`(外侧重跑测试 + 断言世界) |
| `BenchmarkReport._compute_summary` 求 `avg_success_rate`、挑 `best_benchmark`(13.3_benchmarks.md:306-315) | 跨基准/跨能力求平均 = 标量失忆在基准层的复发(13.0e),且合成不同基准违反 13.0b.3"主指标+约束+分解,不合成";`benchmark_runner.summarize` 跨 run 直接 `ValueError` | 13.0b.3;13.0e;`benchmark_runner.py:summarize` |
| `AgentStandardsReadiness` 用 `hasattr` 探属性 + 硬编码 0.8/0.75/0.7(13.3_benchmarks.md:430-462),自称"示意性" | 三份源码里没有对应的合规判卷器;hasattr 探到的是**属性名存在**,不是属性下有执法(`CC --bare` 的 30 处 gate、Codex 的 `deny(print_stdout)` 才是执法物);合规分与 harness 质量分是两把尺,不能混 | CC `src/utils/envUtils.ts:50-67`;Codex `exec/src/lib.rs:1-4`;无合规 API 可引 |
| 13.3.5 "同一底座模型在不同 Harness、工具权限和执行环境中的表现差异巨大"(:478) | 方向与三家设计一致(隔离/权限/配置都被单独列为可变量、配置需回显),但 GAIA/WebArena/SWE-bench/AgentBench 的题量、等级、发布时间等数字在三份源码里都不可验证,本节不替其背书 | 诚实账第 2 条 |

**自检**:①三家是否内置学术基准判卷器—无(13.3b.1 开头实证);②"复现基准"的第一步是什么—造一个能非交互驱动、把身份与读数吐成机器可读记录的接缝,而不是在 harness 里写一个字符串匹配判卷器;③判卷应该读 final_text 还是世界状态—世界状态(dsh 逐字节 + 外侧重跑);④一道题在 agent 之前就先绿了怎么办—题无效,不调用 agent;⑤跨基准能不能求平均—不能(13.0b.3 / 13.0e),按 run 出计数。

> **诚实账(五条)**:①三份仓里没找到内置学术基准判卷器,不等于它们从没跑过基准——CC 的 `SWE_BENCH_*` 环境变量正说明它被外部 SWE-bench 运行器驱动过,运行器不在本仓;②GAIA(466 题)/WebArena(812 题)/SWE-bench(2,294 / Verified 500)/AgentBench(1,447 题)的题量、难度分级与发布信息在 CC/Codex/dsh 三份源码里不可验证,本节未独立核实,引用以原始论文/官方页为准;③dsh 的 `coding-task.e2e.ts` 是 key-gated 的真模型冒烟测试,不是全量 SWE-bench runner,本节反推的是它的判卷形状不是它的规模;④`BenchmarkRunner` 只支持单命令退出码 + 保护文件哈希两种判据,未做 WebArena 式渲染世界状态或多步轨迹判卷,也未接真实 harness 进程(agent 以 fake async callable 注入,与 13.2b 同一纪律),且不带题集加载/抽样(无种子抽样没有意义,先不提供);⑤`--bare`/`--dangerously-skip-permissions`/`danger-full-access` 的安全含义各自有显式警告,跨章分账见第 12 章。本文未 commit。
