# SWE-bench Pro

`kairyu-bench` による `kairyu-auto-max` の実測値を、他モデルの公開値と並べたものです。単位は `%`。`—` は公開値なしで、0 点ではありません。

| モデル | スコア |
| --- | ---: |
| Fable 5 | 80.3 |
| Fugu Ultra | 73.7 |
| **kairyu-auto-max（実測・2026-08-26 run）** | **69.22** |
| Qwen3.8 MAX | 67.7 |
| GPT-5.6 Sol | 64.6 |
| GLM-5.2 | 62.1 |
| kairyu-auto-max（実測・2026-08-23 run） | 62.11 |
| Fugu | 59.0 |
| DeepSeek-V4-Flash-0731 | — |
| Kimi K3 | — |

## 実測値について

| run-id | 実行期間（JST） | resolved | スコア |
| --- | --- | ---: | ---: |
| `swe-bench-pro-full-4w-20260826-r2`（最新） | 2026-08-26 16:07 〜 2026-08-29 02:19 | 506/731 | **69.22** |
| `swe-bench-pro-full-4w-20260823` | 2026-08-23 16:33 〜 2026-08-25 08:48 | 454/731 | 62.11 |

- どちらも公開テスト split 全 731 問のフル実行（`--limit` なし）、公式評価器 `scaleapi/SWE-bench_Pro-os` による採点、4 並列、1 試行です。dataset・エージェント（mini-swe-agent）・評価器・endpoint fingerprint は両 run で同一で、`kairyu-bench` 側の条件差はありません。
- 最新 run では 8 問で mini-swe-agent のタスクコンテナ起動（`docker run`）が exit 125 で失敗し、空パッチのまま未解決として集計されています（分母 731 に含む）。この 8 問を除いても採点方法上スコアは変わりません。
- 完全な成果物は `results/<run-id>/` に保全しています。

他モデルの値は各提供元の公開値（Anthropic、Sakana AI、Qwen、OpenAI、Z.ai）で、測定条件は同一ではありません。
