# Bruce

**English** · [简体中文](./README.zh-CN.md)

Bruce is a computer science undergraduate at Shanghai University. He primarily uses **Go** and **Python** in an AI-driven development workflow. His current interests include coordinating AI agents on long-running projects and translating lessons from incidents and day-to-day engineering into project guidelines and quality gates.

## Selected work

[**AskSolver**](https://github.com/tyRant-yun/AskSolver) is an open source tool for reviewing poker hands. The solver computes strategies locally. An AI assistant can query those results to explain individual decisions. During a review, players can check the frequency and expected value of each action against the assistant’s explanation.

The desktop app uses Go, TypeScript and React. The solver uses Rust and CUDA.

[Website](https://tyrant-yun.github.io/AskSolver/en/) · [Windows releases](https://github.com/tyRant-yun/AskSolver/releases/latest) · [Solver core](https://github.com/tyRant-yun/AskSolver-Core) · [Discussions](https://github.com/tyRant-yun/AskSolver/discussions)

## Engineering notes

### Coordinating coding agents across sessions

Work on AskSolver’s agent harness was split across five sessions covering data, execution, performance, UI and independent evaluation. Each session had its own Git worktree and a [shared agreement on interfaces and file ownership](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md).

A useful [handoff](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/AGENTS.md) preserves the reasoning behind the next experiment. In one [CUDA profiling run](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/task-packs/solver-cuda-recheck-2026-12-10.md), 50 GPU iterations accounted for just 59.5 ms of a 1.27-second cold start. With the inputs, quality target and timing breakdown on record, the next session could reproduce the run and investigate initialization and data preparation first.

### Agent harness design and evaluation

A tool call can succeed while the screen still shows the previous analysis. Under the [display contract](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md), the app reports the result ID after rendering. The harness marks the action complete only when that ID matches the request.

An [independent Python program](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/research/agent-harness-independent-gate.md) computes the expected values for numerical tests. It imports no application or solver code, reducing the risk that the test reproduces the same calculation error.

### Request size and test infrastructure

For common read-only queries, the agent selects tool descriptions by task and omits duplicate context. Across [three local experiments with scripted responses](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/agent-wire-optimization.md), total request bytes fell by **24.7% to 33.1%**. Model calls and underlying data reads stayed constant. The experiments did not measure latency or cost with a live model.

A [test planner](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/test-impact-plan.md) recommends checks based on the scope of a change. For a layout edit, browser tests can load a saved study and exercise the affected controls without running the solver again.
