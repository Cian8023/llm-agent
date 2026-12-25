# 本地改动说明（MODIFICATIONS）

本目录是第三方开源代码的**原样归档**，不是原创。

## 来源

| 项 | 内容 |
|---|---|
| 论文 | Select-And-Extract: A Lightweight Plugin for Retrieval-Augmented Generation |
| 作者 | Chenming Tang, Jiawei Han |
| 会议 | AAAI 2027 |
| arXiv | 2608.00658 |
| 原仓库 | `https://github.com/JamyDon/SANE` |
| 克隆方式 | 经 `https://gitclone.com/github.com/JamyDon/SANE.git` 镜像（github.com 直连 TLS 失败） |
| 许可 | Apache 2.0，见本目录 `LICENSE`（未修改） |
| 归档时点 | 2026-12-25，commit `0062c66` |

## 本地改动清单（3 个文件 + 1 个环境变量）

改动目的只有一个：让官方代码能接通阿里云百炼的 API。**算法逻辑、prompt、评测方式均未改动。**

### 1. `sane/core/model_registry.py`

新增一个 provider 和一个模型条目（各 5 行，均为追加，未改原有条目）：

```python
"bailian": ProviderConfig(
    name="Aliyun Bailian",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key_env="BAILIAN_API_KEY",
),
# ...
"deepseek-v4.1-flash-1214": ModelEntry(
    model="deepseek-v4.1-flash-1214",
    provider="bailian",
    extra_body={"thinking": {"type": "disabled"}},
),
```

**原因**：官方默认模型 `deepseek-v4-flash` 走 `api.deepseek.com`，本地无可用 key。改用百炼托管的同名系列，模型名带 `-1214` 后缀。`thinking: disabled` 不可省——该模型是思考型，不关思考时 `max_tokens` 会被 `reasoning_content` 吃光，返回空 `content` 且 `finish_reason` 仍是 `stop`，不会报错。

### 2. `config/hotpotqa.yaml`

```yaml
llm:
  model: deepseek-v4.1-flash-1214     # 原 deepseek-v4-flash
embedding:
  api:
    model: text-embedding-v3          # 原 Qwen3-Embedding-0.6B
    dimension: 1024                   # 实测返回 1024 维
```

**原因**：原 embedding 是本地模型，本地无 GPU 可用环境；改用百炼 API，维度恰好一致。

### 3. 环境变量 `EMBED_API_BATCH_SIZE=10`（非文件改动）

`sane/embedding/api.py:9` 的默认批量是 100，但百炼 `text-embedding-v3` **单次请求上限 10 条文本**。而 `benchmarks/hotpotqa/runner.py:58-75` 会把每个段落按 512 token 再切 chunk，10 个段落常变成 11-12 条，直接触发：

```
400 InvalidParameter: batch size is invalid, it should not be larger than 10
```

实测约 3% 的题会踩到。用环境变量覆盖，不改源码。

### 4. `benchmarks/hotpotqa/runner.py`

在 `_process_instance()` 的 `try` 后新增 `except` 分支（约 15 行）：单题异常时返回空答案、记 0 分，并在 `_error` 字段留痕。

**原因**：原代码只有 `try/finally`，没有 `except`，因此任何单题异常都会经 `future.result()` 抛出，**整批 1000 条全部作废**。实测 ext-only 配置因一条题目的文本触发百炼内容审核（`400: Input text data may contain inappropriate content`）而导致整批失败，故补上容错。

**影响面**：仅在异常时触发。其余三个配置在本实验中没有异常，结果不受此改动影响。

## 未改动但需注意

- `sane/llm/openai_client.py` 的 `max_tokens` 来自 yaml（512）。关思考后这个值足够；若改回开启思考，需同步调大。
- `sane/embedding/api.py:33` 强制 `TLSv1_2`（原作者为绕开 macOS 的 SSL 问题）。阿里云兼容 TLS 1.2，实测可通过，未改动。
- `data/` 与 `runs/` 未归档：前者是 43.5 MB 数据集缓存（可由脚本重新下载），后者是本次实验产物（已单独放在 `experiments/hotpotqa-1000/`）。
