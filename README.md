# LLM Agent / RAG 实验：SANE 模块消融

在 HotpotQA 上对 AAAI 2027 论文 **SANE** 做模块消融，观察 synopsis 选择与 blueprint 抽取两个组件各自的贡献。

> **口径声明**：这是**独立配置下的同构消融**，不是论文复现。论文 Table 7 的消融在 MuSiQue / FinanceBench / LongMemEval 上做（**不含 HotpotQA**），backbone 是 Qwen3.5-9B，embedding 是 Qwen3-Embedding-0.6B。本实验用 HotpotQA + deepseek-v4.1-flash + text-embedding-v3，**数值不可直接对照，只对照模块相对重要性的方向**。

**当前状态**：四配置 × 1000 条已跑完（2026-12-25），详见 [experiments/hotpotqa-1000](experiments/hotpotqa-1000/README.md)

## 结果速览

| 配置 | EM | 相对 baseline |
|---|---|---|
| baseline（纯 RAG） | 0.5460 | — |
| full（SANE） | **0.6620** | **+11.60** |
| 只开 selection | 0.6570 | +11.10 |
| 只开 extraction | 0.5530 | +0.70 |

**selection 贡献了几乎全部收益；extraction 在强 backbone 上边际贡献仅 +0.50，却让 token 消耗翻倍。** 完整数据、口径说明与复现命令见实验目录 README。

## 目标与产出

- 能力轨：精读 RAG 综述与 SANE 原文，能无稿讲 5 分钟
- 产物轨：四配置对比表 + 实验报告 + 失败案例分析
- 硬截止：**2027-05-31** 冻结，仓库打 tag 归档
- 说明：原写 2027-06-30，与保研材料 5 月底定稿冲突，2026-12-25 改为 5-31

## 仓库结构

```text
docs/                        计划与设计文档、选题清单、论文 PDF
notes/                       论文结构化摘要（一篇一个文件）
blockers.md                  卡点记录
glossary.md                  术语表
third_party/SANE/            AAAI 2027 官方代码原样归档（Apache 2.0）
  └ MODIFICATIONS.md         本地改动清单（4 处，均为接通百炼 API）
experiments/hotpotqa-1000/   四配置消融结果
  ├ config-snapshot/         改动过的 yaml / model_registry / runner / .env.example
  └ results/                 四配置的 summary / predictions / eval-results
```

> 代码是第三方开源项目，**不是我写的**。我的改动只有接通百炼 API 与加单题容错，逐条记录在 `third_party/SANE/MODIFICATIONS.md`。

## 实验设置

- **数据集**：HotpotQA dev（HF `hotpotqa/hotpot_qa`），7,405 条全量可用；**本实验取前 1000 条**（题型分布 80.7% bridge / 19.3% comparison，与全量的 79.9% / 20.1% 一致，无抽样偏倚）
- **模型**：LLM = 阿里云百炼托管 `deepseek-v4.1-flash-1214`（**必须关闭思考**，否则 `max_tokens` 被 reasoning 吃光、返回空答案且不报错）；embedding = 百炼 `text-embedding-v3`（1024 维，**单批上限 10 条**，需设 `EMBED_API_BATCH_SIZE=10`）
- **指标**：EM / F1、平均 LM 调用次数、平均耗时、token 消耗
- **变量**：`selection_enabled` × `extraction_enabled` 的 2×2 组合，只改 yaml 或用 `--overrides sane.xxx`，不改代码
- **代码**：`third_party/SANE`（AAAI 2027 官方实现，arXiv 2608.00658；本地改动见该目录 `MODIFICATIONS.md`）

| 配置 | method | selection | extraction |
|---|---|---|---|
| baseline | `rag` | — | — |
| full | `sane` | true | true |
| sel-only | `sane` | true | false |
| ext-only | `sane` | false | true |

> **与论文的三处不同——所以结论只能写「HotpotQA 上的同构消融」，不能写「复现论文」**
>
> | 维度 | 论文 Table 7 | 本实验 |
> |---|---|---|
> | 消融数据集 | MuSiQue / FinanceBench / LongMemEval（**不含 HotpotQA**） | HotpotQA 前 1000 条 |
> | backbone | Qwen3.5-9B（本地） | deepseek-v4.1-flash-1214（API） |
> | embedding | Qwen3-Embedding-0.6B（本地） | text-embedding-v3（API） |
>
> 数值不可直接对照，只能对照模块相对重要性的**方向**。

## 为什么不做 ReAct

原计划是复现 ReAct（few-shot 示例数 1/2/6 消融），2026-12-25 实测后放弃，原因四条：

1. 官方代码用 `text-davinci-002`（已下线）+ `openai.Completion` 旧接口，跑不了
2. `wikienv.py:100` 直连 `en.wikipedia.org`，当前网络不通；走代理单次请求 TLS 就断
3. 官方是爬 HTML 页面（非 API），且无 User-Agent，维基会返回 403
4. 500 题 × 2 遍 × 3 组 × 每题 3 次 Search ≈ 9000-12000 次抓取，必被限流

更关键的是：**降级到本地 10 段候选后，检索难度被抹平，few-shot 的结论方向可能反转且无法归因**。花 20 小时得到一个不能解释的结果，不划算。

ReAct 论文本身仍要读——理解 `Thought → Action → Observation` 循环对设计 Agent 交互有直接帮助。

## 相关文档

- 路线与选题：`docs/LLM_Agent_RAG_选题与路线清单.md`
- 执行手册：`寒假执行手册/winter-p1-research.html`
