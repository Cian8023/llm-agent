# HotpotQA · SANE 模块消融（1000 条）

> 一句话结论：**selection 贡献了几乎全部收益（+10.90 EM），extraction 在强 backbone 上边际贡献仅 +0.50，但成本翻倍。**

执行日期 2026-12-25。本文所有数字都可在 `results/` 里逐题复核。

## 1. 实验条件

| 项 | 设置 |
|---|---|
| 数据集 | HotpotQA `distractor` split=validation，取**前 1000 条** |
| 抽样偏倚 | 前 1000 条 bridge 80.7% / comparison 19.3%；全量 7405 条为 79.9% / 20.1%，无系统偏倚 |
| 每题候选 | 10 段（2 gold + 8 干扰），99.2% 的题正好 10 段 |
| backbone | `deepseek-v4.1-flash-1214`（阿里云百炼托管，**已关闭思考模式**） |
| embedding | `text-embedding-v3`，1024 维 |
| 检索预算 | w=10（宽池），k=3（最终保留） |
| 并发 | 8 workers |
| 评测 | 官方 EM / F1（lexical，大小写与冠词归一） |
| 代码 | `../../third_party/SANE`，改动见该目录 `MODIFICATIONS.md` |

## 2. 四配置结果

| 配置 | EM | F1 | LLM 调用 | Prompt tokens | Completion tokens | 耗时 | 相对 baseline |
|---|---|---|---|---|---|---|---|
| `rag`（baseline） | 0.5460 | 0.6884 | 1,000 | 480,406 | 4,600 | 150.6s | — |
| `sane` full | **0.6620** | **0.8206** | 3,000 | 2,675,032 | 127,007 | 405.9s | **+11.60** |
| `sane` 只开 selection | 0.6570 | 0.8103 | 2,000 | 1,522,713 | 11,865 | 269.0s | +11.10 |
| `sane` 只开 extraction | 0.5530 | 0.7037 | 1,998 | 1,622,506 | 110,057 | 289.4s | +0.70 |

四配置合计消耗 **655 万 tokens**，按百炼 flash 档估算约 17-20 元。

## 3. 两种口径，不要混用

**口径 A：相对 baseline**（回答"这个模块单独值多少"）

- selection 单独：+11.10
- extraction 单独：+0.70
- 两者合计：+11.60

**口径 B：相对 full**（回答"少这一个模块会掉多少"，**这才是论文 Table 7 的口径**）

- 去掉 selection（full − sel-only）：**−10.90**
- 去掉 extraction（full − ext-only）：**−0.50**

写报告和面试时必须说清用的是哪个口径。B 才是与论文可对照的那个。

## 4. 与论文的对照

论文 Table 7（backbone = Qwen3.5-9B，在 MuSiQue / FinanceBench / LongMemEval 上）：

| 模块 | 论文（去掉它掉多少） | 本实验（去掉它掉多少） | 比值 |
|---|---|---|---|
| selection | −13.09 | −10.90 | 0.83 |
| extraction | −4.58 | −0.50 | 0.11 |

**selection 的效应量级与论文基本吻合（83%），extraction 只有论文的 1/9。**

注意这是**不同数据集 + 不同 backbone** 下的对比，数值不可直接比。能说的只有：模块相对重要性排序一致（selection ≫ extraction），但两者的差距在强模型上被拉得更大。

## 5. 关键发现

**① selection 是主因，且与模型能力关系不大**

selection 解决的是 "retrieval failure"——embedding 召回的 top-3 可能不是最有用的 3 段。这是检索覆盖问题，换更强的 LLM 也不会自动变好，所以效应量级稳定。

**② extraction 在强 backbone 上几乎无用（假说，未确证）**

extraction 解决的是 "reading failure"——模型读不懂长文档。但 `deepseek-v4.1-flash` 本身就能读好，所以证据表帮不上忙，反而增加了中间环节的误差。

支持这个假说的证据：extraction 让 completion token 从 11,865 涨到 127,007（10.7 倍），但 EM 只涨 0.50。

**这条目前只是假说。** 要确证需要把 backbone 换成弱模型（如 Qwen3.5-9B）重跑同一组消融，本实验没做。

**③ 性价比拐点在 sel-only**

| 配置 | 增益 / baseline | Prompt tokens / baseline | 每 1 个 EM 点花多少 token |
|---|---|---|---|
| sel-only | +11.10 | 3.17× | 137K |
| full | +11.60 | 5.57× | 231K |

**sel-only 用 57% 的 token 拿到 96% 的收益。** 如果只能保留一个模块，应该保留 selection。

## 6. 局限与已知偏差

1. **extraction 的 −0.50 可能被低估**：ext-only 有 **1 条**题目触发百炼内容审核（`400: Input text data may contain inappropriate content`），按 0 分计入。这条题在另外三个配置里可能答对，所以 ext-only 的 0.5530 略微偏低。影响上限 0.1 个百分点，不影响结论。
2. **只跑了一遍**，没有多 seed 复跑。temperature=0，理论上确定，但云端模型仍可能有微小波动。
3. **论文的消融不含 HotpotQA**，本实验是延伸而非复现，数值不可对照。
4. **HotpotQA distractor 的候选池只有 10 段**，selection 的空间比 MuSiQue（20 段、多跳）小。在更难的数据集上 selection 的绝对增益可能更大。
5. `metrics.json`（每题分阶段耗时与 token，共约 11 MB）未入库，需要时用第 7 节的命令重跑生成。

## 7. 复现

```powershell
# 环境见 third_party/SANE/MODIFICATIONS.md，关键是这行：
$env:EMBED_API_BATCH_SIZE = "10"
Set-Location <SANE 仓库根目录>

# baseline
python -m benchmarks.hotpotqa.run --method rag --limit 1000 --workers 8 --output-dir runs/full1000/rag

# full
python -m benchmarks.hotpotqa.run --method sane --limit 1000 --workers 8 --output-dir runs/full1000/full

# sel-only
python -m benchmarks.hotpotqa.run --method sane --limit 1000 --workers 8 `
  --overrides "sane.extraction_enabled=false" --output-dir runs/full1000/selonly

# ext-only
python -m benchmarks.hotpotqa.run --method sane --limit 1000 --workers 8 `
  --overrides "sane.selection_enabled=false" --output-dir runs/full1000/extonly
```

> `--overrides` 的 key **必须带 `sane.` 前缀**。写成 `extraction_enabled=false` 会被 `_apply_overrides()` 静默跳过，只在终端打一行 Warning，然后你会得到四组一模一样的数字。

## 8. 产物

```
config-snapshot/
  hotpotqa.yaml        本次使用的配置
  model_registry.py    改动过的模型注册（bailian provider）
  runner.py            改动过的 runner（单题容错）
  .env.example         环境变量模板

results/
  <配置>.summary.json     汇总指标
  <配置>.predictions.jsonl  逐题预测（question_id / hypothesis / answer）
  <配置>.eval-results.jsonl 逐题 EM / F1
```

`summary.json` 与 `eval-results.jsonl` 足以复核上表每一个数字；`predictions.jsonl` 用于失败案例分析。
