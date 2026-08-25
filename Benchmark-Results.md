# kairyu-bench 実測スコア

`kairyu-bench` が公式ハーネスで実測したスコアの記録です。単位はすべて `%`。

他モデルの値は各提供元・第三者機関の公開値で、[`docs/model-comparison.md`](https://github.com/ytworks/kairyu-bench/blob/main/docs/model-comparison.md) から転記しています。**測定条件が同一とは限らない**ため、比較は参考値として扱ってください（末尾の「比較時の注意」を参照）。

## サマリ

| Benchmark | kairyu-auto-max（実測） | 評価数 | 採点方式 | 測定日 |
| --- | ---: | ---: | --- | --- |
| SWE-bench Pro | **62.11** | 731/731 | `swebench-official-resolved-percent` | 2026-08-25 |
| Terminal-Bench 2.1 | **58.43** | 89/89 | `harbor-official-task-reward` | 2026-08-22 |

## SWE-bench Pro

公開テスト split 全 731 問をフル実行。resolved **454/731 = 62.11%**。

| モデル | スコア | 種別 |
| --- | ---: | --- |
| Fable 5 | 80.3 | 公開値 |
| Fugu Ultra | 73.7 | 公開値 |
| Qwen3.8 MAX | 67.7 | 公開値 |
| GPT-5.6 Sol | 64.6 | 公開値 |
| GLM-5.2 | 62.1 | 公開値 |
| **kairyu-auto-max** | **62.11** | **実測（本ハーネス）** |
| Fugu | 59.0 | 公開値 |
| DeepSeek-V4-Flash-0731 | — | 公開値なし |
| Kimi K3 | — | 公開値なし |

GLM-5.2 の公開値 62.1 とほぼ同水準、Fugu（59.0）を上回り、GPT-5.6 Sol（64.6）を 2.5 ポイント下回る位置です。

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

1 問あたり中央値 7.8 分、平均 13.0 分、最長 252.7 分（gravitational/teleport）。60 分超は 731 問中ごく少数で、所要時間と resolved 率の間に明確な相関は見られませんでした（10 分未満 64.5% に対し 60 分超 62.5%）。

### 実行条件

| 項目 | 値 |
| --- | --- |
| run-id | `swe-bench-pro-full-4w-20260823` |
| dataset | `ScaleAI/SWE-bench_Pro` @ `7ab5114912baf22bb098818e604c02fe7ad2c11f` |
| 評価器 | 公式 `scaleapi/SWE-bench_Pro-os` + `jefzda/sweap-images` |
| エージェント | `SWE-agent/mini-swe-agent` @ `a83fcae82d2a08f0ee0c688f9d137b3566c097f8`（v2.4.6） |
| 並列数 | 4（`KAIRYU_BENCH_SWEBENCH_PRO_WORKERS=4`） |
| 試行回数 | 1 |
| endpoint fingerprint | `sha256:266f192499114634` |
| 所要時間 | 40 時間 15 分（2026-08-23 16:33 〜 2026-08-25 08:48 JST） |
| エラー | 0（生成失敗・評価失敗・クリーンアップ失敗いずれもなし） |

## Terminal-Bench 2.1

全 89 タスクをフル実行。mean reward **58.43%**。

| モデル | スコア | 種別 |
| --- | ---: | --- |
| GPT-5.6 Sol | 88.8 | 公開値 |
| Kimi K3 | 88.3 | 公開値 |
| Fable 5 | 88.0 | 公開値 |
| Qwen3.8 MAX | 86.6 | 公開値 |
| DeepSeek-V4-Flash-0731 | 82.7 | 公開値 |
| Fugu Ultra | 82.1 | 公開値 |
| GLM-5.2 | 81.0 | 公開値 |
| Fugu | 80.2 | 公開値 |
| **kairyu-auto-max** | **58.43** | **実測（本ハーネス）** |

### 実行条件

| 項目 | 値 |
| --- | --- |
| run-id | `terminal-bench-terminus2-full-4w-20260822-r2` |
| dataset | `terminal-bench/terminal-bench-2-1` @ `2.1` |
| ハーネス | Harbor @ `ea2fee78517f2e591bad69fcf1e6731f9c23ec99` |
| エージェント | `terminus-2` |
| 並列数 | 4 |
| 試行回数 | 1 |
| endpoint fingerprint | `sha256:f706447b7253bbe3` |
| 所要時間 | 6 時間 21 分（2026-08-22 23:07 〜 2026-08-23 05:28 JST） |

## 比較時の注意

- **測定条件は同一ではありません。** 他モデルの値は各提供元が独自の足場・試行回数・プロンプトで測定したもので、本ハーネスの実測値と厳密な同条件比較にはなりません。
- **試行回数は 1 回**です。複数試行の平均を公開しているモデルとは分散の扱いが異なります。
- SWE-bench Pro の公開テスト split（731 問）を使用しています。商用 split は対象外です。
- 2 つの実測値は endpoint fingerprint が異なります（`266f1924…` と `f706447b…`）。同一モデル ID `kairyu-auto-max` ですが、エンドポイント構成が同一である保証はありません。
- Terminal-Bench はエージェント実装（`terminus-2`）の性能を強く含みます。他モデルの公開値は各社独自のエージェント足場による測定です。

## 生データ

各 run の完全な成果物（`report.md` / `report.json` / `normalized/` / 問題単位の予測・評価結果・ログ）はリポジトリの `results/<run-id>/` に保全しています。
