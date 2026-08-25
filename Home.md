# kairyu-bench Wiki

`kairyu-bench` は、ローカルの OpenAI 互換 API に対して各ベンチマークの**公式ハーネス**をそのまま実行し、スコアを正規化して記録するランナーです。

## ページ

- **[Benchmark Results](Benchmark-Results)** — 実測スコアと他モデル公開値との比較

## 実測済みスコア（`kairyu-auto-max`）

| Benchmark | スコア | 評価数 |
| --- | ---: | ---: |
| SWE-bench Pro | 62.11% | 731/731 |
| Terminal-Bench 2.1 | 58.43% | 89/89 |

詳細と比較表は [Benchmark Results](Benchmark-Results) を参照してください。

## 関連

- リポジトリ: [ytworks/kairyu-bench](https://github.com/ytworks/kairyu-bench)
- 他モデルの公開値カタログ: [`docs/model-comparison.md`](https://github.com/ytworks/kairyu-bench/blob/main/docs/model-comparison.md)
- 実行手順: [`AGENTS.md`](https://github.com/ytworks/kairyu-bench/blob/main/AGENTS.md)
