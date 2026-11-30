# 模型测评基线

下表收录 2026-11-30 版 Wiki 的参考成绩，单位为百分数。表中的「—」表示原表留空或标为 `/`。同一列里的结果可能使用不同的脚手架、采样次数或模型版本，具体条件见下文。[Wiki 固定版本](https://github.com/llauren48/AutoEval-Platform/wiki/%E6%B5%8B%E8%AF%84%E5%9F%BA%E7%BA%BF/1d562888690c564b0678aa5ce1a6cddf776746d5)

## 全量成绩

| 模型 | GPQA Diamond | DeepSWE | MMMU-Pro | SWE-bench Multilingual | SWE-bench Pro | Terminal-Bench 2.1 | Terminal-Bench 4.0 |
| --- | ---: | --- | ---: | ---: | ---: | --- | --- |
| Mistral-Large-4-1T-A52B | 88.89（mean@8） | 61.7（版本待确认） | 77.66（mean@2） | — | — | — | — |
| Step-5-Preview | 93.5 | 67.7（v1.1，SWE-agent） | 76 | — | — | — | — |
| Kimi-K3.1 Pro | 94.2 | 75.5（v1.1，Claude Code） | 84.1 | — | — | — | 65.7（Claude Code） |
| MiniMax-M3.1-Flash | 89.9 | 73.7（v1.1，mini-SWE-agent 2.4.5，512K 上下文） | 79.13 | — | — | — | 38.1（Codex 0.149.1） |
| DeepSeek-V4.1-Flash-1017 | 92.2 | 77.0（v1.1，Mini-SWE-V2） | 80.6 | — | — | — | 42.3（Claude Code） |
| Qwen3.8-Flash-Next | 91.7 | 58.7（v1.1，mini-SWE-agent） | 77.1 | 81 | 62.5 | 待补（Claude Code） | — |
| GLM-5.3-Flash | 91.2 | 63.4（v1.1，mini-swe-agent） | 76.8 | — | — | 75.28、84.3（见下文） | — |
| GLM-5.3 | 88.1 | 66.9（v1.1，mini-swe-agent） | — | — | — | 88.2（Claude Code） | — |

原表中 HLE、SWE-bench Verified、MMMU 和 VideoMME 的全量列均为空。Mistral 的 DeepSWE 成绩缺少版本和脚手架，暂仅列于此表。GLM-5.3-Flash 的 Terminal-Bench 2.1 单元格原文为「75.28　84.3Claude Code」，两项成绩各自对应的条件待核对。

## 测评条件与成绩出处

| 模型 | 条件 |
| --- | --- |
| Mistral-Large-4-1T-A52B | temperature=1.0，top_p=0.95，禁用 top_k，无固定 seed，reasoning_effort=medium。对照 GPQA Diamond 和 MMMU-Pro 时，分别按 8 次和 2 次采样取均值。 |
| Step-5-Preview | temperature=1.0，top_p=0.95，top_k=0，reasoning_effort=high。DeepSWE v1.1 使用 SWE-agent。 |
| Kimi-K3.1 Pro | 默认 reasoning_effort=max，temperature=1.0，top_p=0.95。仓库目录为 `Kimi-K3.1-Pro/`，与 `Kimi-K3/` 对应不同模型版本。 |
| MiniMax-M3.1-Flash | temperature=1.0，top_p=0.95，reasoning_effort=max。DeepSWE 使用 512K 上下文。沿用仓库目录名 `Minimax-m3.1-flash/`。 |
| DeepSeek-V4.1-Flash-1017 | GPQA Diamond 和 MMMU-Pro 来自 Wiki 所引的 Kimi-K3.1 对照表。模型行记录 temperature=1.0，top_p=1.0，reasoning_effort=max，1M 上下文，max_tokens ≥ 256K。Agent 的 max_steps=500，timeout=6h。 |
| Qwen3.8-Flash-Next | 三项 SWE 测评均使用 temperature=1.0，top_p=0.95 和 256K 上下文。DeepSWE 取 Claude Code 和 mini-SWE-agent 两者的最高分，原始出处待补。SWE-bench Multilingual 使用 mini-SWE-agent。SWE-bench Pro 使用 Claude Code。来源说明该基准修正了问题任务并重新测评对照模型，Claude-Opus-4.6 (Max) 沿用官方成绩。 |
| GLM-5.3-Flash、GLM-5.3 | DeepSWE 使用 mini-swe-agent、temperature=0.95、top_p=1.0、400K 上下文和 6 小时超时。Terminal-Bench 2.1 使用 Claude Code 2.1.207、temperature=1.0、top_p=1、max_new_tokens=65536 和 6 小时超时。GLM-5.3 的 GPQA Diamond 来自 Wiki 所引的 DS V4.1 对照表。GLM-5.3-Flash 的 MMMU-Pro 成绩旁附有量化模型链接，使用时需核对权重版本。[Wiki 所引模型卡](https://huggingface.co/nvidia/GLM-5.3-Flash-NVFP4) |

## 20% mini 子集

| 模型 | DeepSWE 20% mini | Terminal-Bench 4.0 20% mini |
| --- | --- | --- |
| Step-5-Preview | 待补官方 API 基线（原表注明“本周”） | — |
| Kimi-K3.1 Pro | 待补官方 API 基线 | 待补官方 API 基线 |
| MiniMax-M3.1-Flash | 45.45%、63.64%、63.64%、77.27% | 待补官方 API 基线 |
| DeepSeek-V4.1-Flash-1017 | 待补官方 API 基线 | 待补官方 API 基线 |
| Qwen3.8-Flash-Next | 待补官方 API 基线 | — |
| GLM-5.3-Flash | 45.45%、50%、63.64%、59.09% | — |
| GLM-5.3 | 原文 `59.0968.1863.6472.73`，分隔符及单位待确认 | — |

Wiki 未说明这些 mini 成绩各次运行的条件与汇总方式。各 SWE-bench 的 mini 列及 Terminal-Bench 2.1 的 20% mini 列均为空。
