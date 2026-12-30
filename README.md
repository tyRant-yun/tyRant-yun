# Bruce

Computer science undergraduate at Shanghai University<br>
Building software with AI, primarily in **Go** and **Python**.

Currently exploring how coding agents collaborate on long-running projects and how lessons from past incidents can shape code reviews and release checks.

**English** · [简体中文](./README.zh-CN.md)

## Selected work

[**AskSolver**](https://github.com/tyRant-yun/AskSolver) is an open-source desktop app for reviewing poker hands. A local solver computes a strategy, and an AI assistant can query the results to explain a decision. Players can check the explanation against the frequency and expected value of each action.

The desktop app uses Go, TypeScript and React. The solver uses Rust and CUDA.

[Website](https://tyrant-yun.github.io/AskSolver/en/) · [Windows releases](https://github.com/tyRant-yun/AskSolver/releases/latest) · [Solver core](https://github.com/tyRant-yun/AskSolver-Core) · [Discussions](https://github.com/tyRant-yun/AskSolver/discussions)

## [Engineering notes](https://tyrant-yun.github.io/)

### [Coordinating coding agents across sessions](https://tyrant-yun.github.io/notes/worktrees/)

Five parallel sessions shared the work on AskSolver’s agent harness. Each had a separate Git worktree and a [defined scope](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md) covering one area of the system. Four handled data, execution, performance and UI. The fifth evaluated their work independently.

A [session handoff](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/AGENTS.md) should explain why the next experiment is worth running. In one [CUDA profiling run](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/task-packs/solver-cuda-recheck-2026-12-10.md), 50 GPU iterations took just 59.5 ms out of a total of 1.27 seconds. Recording the inputs, quality target and timing breakdown gave the next session a reproducible baseline for investigating initialization and data preparation.

### [Verifying what an agent actually displayed](https://tyrant-yun.github.io/notes/agent-harness/)

A tool call can succeed while the screen still shows an earlier analysis. Under AskSolver’s [display protocol](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md), the app reports the result ID after rendering. The harness checks that ID against the request before marking the task complete.

For numerical tests, a [standalone Python program](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/research/agent-harness-independent-gate.md) computes the expected values without importing the solver or application code. That reduces the risk of reproducing the same bug in both the implementation and its tests.

### [Reducing request size and avoiding redundant tests](https://tyrant-yun.github.io/notes/request-size/)

For common read-only queries, AskSolver sends only the relevant tool definitions and removes duplicate context. In [three local tests with scripted model responses](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/agent-wire-optimization.md), this reduced total request size by **24.7% to 33.1%** without changing the number of model calls or data reads. The tests did not measure latency or cost with a live model.

A [test planner](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/test-impact-plan.md) recommends checks based on the files that changed. For a layout change, browser tests can open a saved study and exercise the affected controls without running the solver again.
