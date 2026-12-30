# Bruce

[English](./README.md) · **简体中文**

上海大学计算机科学专业本科生。常用 **Go** 和 **Python**，用AI驱动开发，近期关注 AI Agent在长期项目中的协作方式，以及项目的事故与经验型长期开发治理与门禁设计。

## 代表作品

一款开源的扑克复盘工具 [**AskSolver**](https://github.com/tyRant-yun/AskSolver) 。求解器在本机计算策略，AI 可以取得并根据计算结果解释具体决策。复盘时可以直接查看每种打法的频率和期望值，核对解释所依据的数据。

桌面端采用 Go、TypeScript 和 React，求解引擎使用 Rust 和 CUDA。

[官网](https://tyrant-yun.github.io/AskSolver/) · [Windows 下载](https://github.com/tyRant-yun/AskSolver/releases/latest) · [求解引擎](https://github.com/tyRant-yun/AskSolver-Core) · [讨论区](https://github.com/tyRant-yun/AskSolver/discussions)

## [工程笔记](https://tyrant-yun.github.io/zh/)

### [多个编程会话如何协作](https://tyrant-yun.github.io/zh/notes/worktrees/)

开发 AskSolver 的 Agent Harness 时，工作分成五部分，分别处理数据、运行流程、性能、界面和独立验收。各会话使用独立的 Git 工作树，动手前先约定[共享接口和文件分工](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md)。

长任务的[交接](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/AGENTS.md)需要保留判断依据。以一次 [CUDA 性能排查](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/task-packs/solver-cuda-recheck-2026-12-10.md)为例，冷启动测试总耗时约 1.27 秒，其中 GPU 的 50 轮迭代只占 59.5 毫秒。实验记录保留了测试输入、质量标准和分项计时，下一轮开发可以先复现实验，再定位初始化和数据准备的开销。

### [Agent Harness 的设计与评测](https://tyrant-yun.github.io/zh/notes/agent-harness/)

工具调用成功后，界面仍有可能显示上一次的分析结果。为此，[展示接口](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/design/agent-harness-contract-v1.md)要求应用在渲染完成后回传实际显示的结果 ID。只有它与本次请求一致，才算展示成功。

数值评测采用[独立的 Python 程序](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/research/agent-harness-independent-gate.md)生成预期值。程序不依赖产品或求解器代码，减少了测试和实现重复同一计算错误的风险。

### [请求优化与测试基础设施](https://tyrant-yun.github.io/zh/notes/request-size/)

针对常见的只读查询，Agent 按任务选择工具说明，省去重复的上下文。在[三组本地模拟实验](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/agent-wire-optimization.md)中，模型调用次数和底层数据读取次数保持不变，请求体总字节数减少了 **24.7% 至 33.1%**。实验未测量线上推理延迟和费用。

开发过程中，[测试规划脚本](https://github.com/tyRant-yun/AskSolver/blob/15713cc4c1171ed819dbb411adf079a63bcee3ba/docs/test-impact-plan.md)根据改动范围推荐检查项。例如，只调整工作台布局时，可以直接加载已有存档，在浏览器里验证受影响的操作，无需重新求解。
