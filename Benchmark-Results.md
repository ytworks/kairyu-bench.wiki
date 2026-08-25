# SWE-bench Pro

`kairyu-bench` による `kairyu-auto-max` の実測値を、他モデルの公開値と並べたものです。単位は `%`。`—` は公開値なしで、0 点ではありません。

| モデル | スコア |
| --- | ---: |
| Fable 5 | 80.3 |
| Fugu Ultra | 73.7 |
| Qwen3.8 MAX | 67.7 |
| GPT-5.6 Sol | 64.6 |
| GLM-5.2 | 62.1 |
| **kairyu-auto-max（実測）** | **62.11** |
| Fugu | 59.0 |
| DeepSeek-V4-Flash-0731 | — |
| Kimi K3 | — |

実測値は公開テスト split 全 731 問のフル実行で、resolved 454/731 = 62.11%。他モデルの値は各提供元の公開値（Anthropic、Sakana AI、Qwen、OpenAI、Z.ai）で、測定条件は同一ではありません。
