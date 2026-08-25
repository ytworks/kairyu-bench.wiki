# kairyu-bench Wiki

`kairyu-bench` は、ローカルの OpenAI 互換 API に対して各ベンチマークの**公式ハーネス**をそのまま実行し、スコアを正規化して記録するランナーです。

## ページ

- **[Benchmark Results](Benchmark-Results)** — 実測スコアと他モデル公開値との比較

## SWE-bench Pro（`kairyu-auto-max` 実測 62.11%、454/731）

| モデル | スコア |
| --- | ---: |
| Fable 5 | 80.3 |
| Fugu Ultra | 73.7 |
| Qwen3.8 MAX | 67.7 |
| GPT-5.6 Sol | 64.6 |
| GLM-5.2 | 62.1 |
| **kairyu-auto-max（実測）** | **62.11** |
| Fugu | 59.0 |

他モデルの値は各提供元の公開値で、測定条件は同一ではありません。詳細・出典・実行条件は [Benchmark Results](Benchmark-Results) を参照してください。

## 関連

- リポジトリ: [ytworks/kairyu-bench](https://github.com/ytworks/kairyu-bench)
- 実行手順: [`AGENTS.md`](https://github.com/ytworks/kairyu-bench/blob/main/AGENTS.md)
