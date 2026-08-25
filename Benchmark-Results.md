# kairyu-bench 実測スコア

`kairyu-bench` が公式ハーネスで実測したスコアの記録です。単位はすべて `%`。

## SWE-bench Pro

公開テスト split 全 731 問をフル実行。resolved **454/731 = 62.11%**。

### 他モデルとの比較

他モデルの値は各提供元・第三者機関の公開値です。**測定条件が同一とは限らない**ため、比較は参考値として扱ってください（末尾の「比較時の注意」を参照）。`—` は公開値なしであり、0 点ではありません。

| モデル | スコア | 種別 | 出典 |
| --- | ---: | --- | --- |
| Fable 5 | 80.3 | 公開値 | Anthropic 公式発表（2026-06-09） |
| Fugu Ultra | 73.7 | 公開値 | Sakana AI Fugu release（2026-07-23） |
| Qwen3.8 MAX | 67.7 | 公開値 | Qwen launch benchmark table（2026-08-03） |
| GPT-5.6 Sol | 64.6 | 公開値 | OpenAI 公式発表（2026-07-09） |
| GLM-5.2 | 62.1 | 公開値 | Z.ai モデルカード（2026-06-16） |
| **kairyu-auto-max** | **62.11** | **実測（本ハーネス）** | 本ページ |
| Fugu | 59.0 | 公開値 | Sakana AI Fugu release（2026-07-23） |
| DeepSeek-V4-Flash-0731 | — | 公開値なし | — |
| Kimi K3 | — | 公開値なし | — |

GLM-5.2 の公開値 62.1 とほぼ同水準、Fugu（59.0）を 3.1 ポイント上回り、GPT-5.6 Sol（64.6）を 2.5 ポイント下回る位置です。最上位の Fable 5（80.3）とは 18.2 ポイントの開きがあります。

### リポジトリ別 resolved 率

| repo | 評価数 | resolved | 率 |
| --- | ---: | ---: | ---: |
| future-architect/vuls | 62 | 47 | 75.8 |
| qutebrowser | 79 | 57 | 72.2 |
| tutao | 20 | 14 | 70.0 |
| protonmail/webclients | 65 | 45 | 69.2 |
| NodeBB | 44 | 30 | 68.2 |
| navidrome | 57 | 38 | 66.7 |
| ansible | 96 | 60 | 62.5 |
| internetarchive/openlibrary | 91 | 54 | 59.3 |
| element-hq/element-web | 56 | 33 | 58.9 |
| gravitational/teleport | 76 | 44 | 57.9 |
| flipt-io/flipt | 85 | 32 | **37.6** |

flipt-io/flipt が全体平均より 24.5 ポイント低く、かつ 85 問と母数が大きいため全体スコアを押し下げています。最上位の future-architect/vuls とは 38.2 ポイントの開きがあります。

### 所要時間の分布

1 問あたり中央値 7.8 分、平均 13.0 分、最長 252.7 分（gravitational/teleport）。所要時間と resolved 率の間に明確な相関は見られませんでした（10 分未満 64.5% に対し 60 分超 62.5%）。

### 実行条件

| 項目 | 値 |
| --- | --- |
| run-id | `swe-bench-pro-full-4w-20260823` |
| dataset | `ScaleAI/SWE-bench_Pro` @ `7ab5114912baf22bb098818e604c02fe7ad2c11f` |
| 評価器 | 公式 `scaleapi/SWE-bench_Pro-os` + `jefzda/sweap-images` |
| エージェント | `SWE-agent/mini-swe-agent` @ `a83fcae82d2a08f0ee0c688f9d137b3566c097f8`（v2.4.6） |
| 採点方式 | `swebench-official-resolved-percent` |
| 並列数 | 4（`KAIRYU_BENCH_SWEBENCH_PRO_WORKERS=4`） |
| 試行回数 | 1 |
| endpoint fingerprint | `sha256:266f192499114634` |
| 所要時間 | 40 時間 15 分（2026-08-23 16:33 〜 2026-08-25 08:48 JST） |
| エラー | 0（生成失敗・評価失敗・クリーンアップ失敗いずれもなし） |

## 比較時の注意

- **測定条件は同一ではありません。** 他モデルの値は各提供元が独自の足場・試行回数・プロンプトで測定したもので、本ハーネスの実測値と厳密な同条件比較にはなりません。
- **試行回数は 1 回**です。複数試行の平均を公開しているモデルとは分散の扱いが異なります。
- 公開テスト split（731 問）を使用しています。商用 split は対象外です。

## 出典

- **Sakana AI** — [Fugu release](https://sakana.ai/fugu-release/), primary, published 2026-07-23, retrieved 2026-08-11
- **Anthropic** — [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5), primary, published 2026-06-09, retrieved 2026-08-11
- **OpenAI** — [Introducing GPT-5.6](https://openai.com/index/gpt-5-6/), primary, published 2026-07-09, retrieved 2026-08-11
- **Qwen** — [Qwen3.8 launch benchmark table](https://qwen.ai/blog?id=qwen3.8), primary image transcription, published 2026-08-03, retrieved 2026-08-11
- **Z.ai** — [GLM-5.2 model card](https://huggingface.co/zai-org/GLM-5.2), primary, published 2026-06-16, retrieved 2026-08-11

公開値は [`kairyu@9a00f39` の参照カタログ](https://github.com/ytworks/kairyu/blob/9a00f39cd60581d70baadb76d7df2737671e790c/kairyu/bench/reference.py) 経由で転記しています。

## 生データ

この run の完全な成果物（`report.md` / `report.json` / `normalized/` / 問題単位の予測・評価結果・ログ）は `results/swe-bench-pro-full-4w-20260823/` に保全しています。
