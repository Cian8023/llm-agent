# LLM Agent / RAG 实验：ReAct 提示消融

在 HotpotQA 固定 500 题子集上复现 ReAct，对比 few-shot 示例数量（1 / 2 / 6）对 EM / F1 的影响。

**当前状态**：第 1 周 — 环境与 API 调用（交付物 ①）

## 目标与产出

- 能力轨：精读 RAG 综述与 ReAct，5 篇结构化摘要，能无稿讲 5 分钟
- 产物轨：可复现的 baseline + 3–5 行对比表 + 失败案例分析
- 硬截止：2027-06-30 冻结，仓库打 tag 归档

## 仓库结构

```text
docs/        计划与设计文档
notes/       论文结构化摘要（一篇一个文件）
blockers.md  卡点记录
glossary.md  术语表
src/         代码（后续添加）
data/        数据子集（后续添加，原始数据不入库）
experiments/ 实验日志与结果（后续添加）
```

## 快速开始

> 待第 2 周补齐：环境安装、数据子集获取、三条复现命令。

## 实验设置

- 数据集：HotpotQA dev 集固定 500 题子集（快照落盘，seed 固定）
- 指标：EM / F1（自写评测脚本）、平均步数、token 消耗
- 变量：few-shot 示例数量 1 / 2 / 6

## 相关文档

路线与选题见 `docs/LLM_Agent_RAG_选题与路线清单.md`。
