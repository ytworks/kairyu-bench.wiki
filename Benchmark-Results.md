# SWE-bench Pro

`kairyu-bench` による実測値を、他モデルの公開値と並べたものです。単位は `%`。`—` は対象評価の公表値が未確認で、0 点ではありません。実測値以外は本リポジトリの [`docs/model-comparison.md`](https://github.com/ytworks/kairyu-bench/blob/main/docs/model-comparison.md) の SWE-Bench Pro 行と同一です。既存モデルは 2026-08-27 に一次ソース照合済み、GPT-6 Astra は 2026-09-05、2026年9月公開の Opus 5.5 などは 2026-09-30 に一次ソースを確認しました。2026-10-11 に Hy4 preview・Atria-Dawn-Preview・Gemini 3.6 Flash・Gemini 3.5 Flash の値と、Claude Haiku 5.5 の行を追加しました。

| モデル | スコア | 出典 |
| --- | ---: | --- |
| **DeepSeek V4.1 Flash（実測・2026-09-11 run）** | **90.56** | 本ページ |
| Claude Opus 5.5 | 89.9 | [S25] |
| Claude Sonnet 5.5 | 81.3 | [S27] |
| Claude Fable 5.1 | 81.2 | [S26] |
| Claude Mythos 5 | 80.3 | [S3] |
| Claude Fable 5 | 80.0 | [S3] |
| Claude Opus 5 | 79.2 | [S18] |
| Fugu Ultra | 73.7 | [S1] |
| **kairyu-auto-max（実測・2026-08-26 run）** | **69.22** | 本ページ |
| Claude Opus 4.8 | 69.2 | [S17] |
| Qwen3.8 MAX | 67.7 | [S6] |
| Hy4 preview | 65.7 | [S35] |
| GPT-5.6 Sol | 64.6 | [S4] |
| Qwen3.8-Flash-Next | 62.5 | [S14] |
| kairyu-auto-max（実測・2026-08-23 run） | 62.11 | 本ページ |
| GLM-5.2 | 62.1 | [S7] |
| Qwen3.8-27B | 61.7 | [S16] |
| **DeepSeek-V4-Flash-0731（実測・2026-09-03 run）** | **61.56** | 本ページ |
| Atria-Dawn-Preview | 59.6 | [S34] |
| GPT-5.5 | 59.4 | [S4] |
| Fugu | 59.0 | [S1] |
| Gemini 3.6 Flash | 58.7 | [S37] |
| **DeepSeek-V4-Flash-Vision-Exp（実測・2026-09-05 run）** | **55.13** | 本ページ |
| Gemini 3.1 Pro | 54.2 | [S19] |
| Gemini 3.5 Flash | 53.9 | [S38] |
| Claude Haiku 5.5 | — | [S33] |
| GPT-6 Astra | — | [S21] |
| GPT-6.1 Sol | — | [S29] |
| GPT-6 Sol | — | [S28] |
| GPT-6 Luna | — | [S28] |
| Grok 4.7 | — | [S30] |
| Gemini 3.8 Flash | — | [S32] |
| Gemma 4 31B | — | |
| GLM-5.3 | — | |
| Kimi K3 | — | |

## 実測値について

| run-id | 実行期間（JST） | resolved | スコア |
| --- | --- | ---: | ---: |
| `swe-bench-pro-full-8w-20260911-r1`（DeepSeek V4.1 Flash） | 2026-09-11 14:16 〜 2026-09-12 02:18 | 662/731 | **90.56** |
| `swe-bench-pro-full-8w-vision-exp-20260905-r1`（DeepSeek-V4-Flash-Vision-Exp） | 2026-09-05 00:39 〜 13:43 | 403/731 | **55.13** |
| `swe-bench-pro-full-8w-20260903-r1`（DeepSeek-V4-Flash-0731） | 2026-09-03 10:20 〜 19:29 | 450/731 | **61.56** |
| `swe-bench-pro-full-4w-20260826-r2`（kairyu-auto-max） | 2026-08-26 16:07 〜 2026-08-29 02:19 | 506/731 | **69.22** |
| `swe-bench-pro-full-4w-20260823`（kairyu-auto-max） | 2026-08-23 16:33 〜 2026-08-25 08:48 | 454/731 | 62.11 |

- 5 run とも公開テスト split 全 731 問のフル実行（`--limit` なし）、公式評価器 `scaleapi/SWE-bench_Pro-os` による採点、mini-swe-agent、1 試行です。
- DeepSeek V4.1 Flash、DeepSeek-V4-Flash-0731、DeepSeek-V4-Flash-Vision-Exp の run は 8 並列、kairyu-auto-max の 2 run は 4 並列です。
- DeepSeek-V4-Flash-0731 run では 94 問が mini-swe-agent の `RepeatedFormatError` で終了し、いずれも未解決として公式評価に含まれています。
- DeepSeek-V4-Flash-Vision-Exp run では 1 問が mini-swe-agent の `RepeatedFormatError`、1 問がタスクコンテナ起動（`docker run`）の exit 125 で終了し、いずれも未解決として公式評価に含まれています。
- `swe-bench-pro-full-4w-20260826-r2` では 8 問で mini-swe-agent のタスクコンテナ起動（`docker run`）が exit 125 で失敗し、空パッチのまま未解決として集計されています（分母 731 に含む）。
- DeepSeek V4.1 Flash の API model_id は `deepseek-v4.1-flash`。正解 662 問・不正解 69 問、所要時間 12 時間 1 分 55 秒で、全 731 問の予測 ID と公式 boolean 評価結果、および実行・正規化結果の `completed` を確認済みです。最後に完了した問題番号 718 は `RepeatedFormatError` で生成を終了し、公式評価は未解決でした。
- 完全な成果物は `results/<run-id>/` に保全しています。

## 比較時の注意

- 他モデルの値は各提供元が独自の足場・試行回数で測定した公開値で、本ハーネス（mini-swe-agent、1 試行）と同条件ではありません。
- Fable 5 の 80.0 はシステムカード（S3, Table 8.1.A）の値です。以前このページに載せていた 80.3 は Mythos 5 の値でした。
- Qwen3.8-27B と Qwen3.8-Flash-Next は Qwen が Claude Code ハーネスで測定した値、Gemini 3.1 Pro は Public サブセットの公表値です。
- DeepSeek V4.1 Flash の 90.56、DeepSeek-V4-Flash-0731 の 61.56 と DeepSeek-V4-Flash-Vision-Exp の 55.13 は本ページの実測値で、提供元の公表値ではありません。GLM-5.3・Kimi K3・Gemma 4 は SWE-bench Pro を公表していません（DeepSWE 等の別ベンチマークのみ）。
- GPT-6 Astra の公式発表（S21）に SWE-bench Pro の公表値は見当たりません（2026-09-05 確認）。同発表の DeepSWE v1.1 **74.1%** は別の評価であり、SWE-bench Pro の値として代入していません。
- Opus 5.5（89.9）、Sonnet 5.5（81.3）、Fable 5.1（81.2）は各システムカードの Table 8.1.A の値で、adaptive thinking・max effort・5 試行平均です（S25–S27）。DeepSeek V4.1 Flash の実測 90.56（1 試行、mini-swe-agent）とは条件が異なるため、順位を断定しません。
- Claude Mythos 5.1 は SWE-bench Pro の単独値が公表されていないため、表に含めていません（S26 は Fable 5.1 / Mythos 5.1 の統合列で、SWE-bench Pro は Fable 5.1 の値）。
- GPT-6.1 Sol・GPT-6 Sol・GPT-6 Luna（S28, S29）、Grok 4.7（S30）、Gemini 3.8 Flash（S32）の公式発表・モデルカードに SWE-bench Pro の公表値はありません（2026-09-30 確認）。各発表の DeepSWE v1.1 の値は別の評価のため代入していません。DeepSeek-V4.1-Flash のモデルカード（S31）にも SWE-bench Pro の公表値はなく、表の値は本ページの実測です。

- 2026-10-11 追加分の条件:
  - Hy4 preview の 65.7 は swe-agent scaffold・最高 reasoning 設定（S35）。
  - Atria-Dawn-Preview の 59.6 は OpenHands v1.23.0・ネットワーク無効・4.5 時間・250 ステップ（S34）。両者とも subset の明記はありません。
  - Gemini 3.6 Flash の 58.7 と 3.5 Flash の 53.9 は Public サブセットで、社内版 Antigravity ハーネスによる Google の自己計測です（3.5 Flash は 5 回平均）。3.5 Flash の値は 3.6 Flash の評価 PDF では 55.1 と再掲されており、資料間で一致しません（S37, S38）。
- Claude Haiku 5.5（2026-10-07）の発表ページに SWE-bench Pro の値はありません。システムカードには到達できず、未確認です（S33）。Gemini 4 Argon・Muse Spark 1.3・MiMo-V2.6・Mistral Large 4 Preview は、一次資料に SWE-bench Pro の値がないか、一次資料に到達できなかったため掲載していません。
- 2026-09-22 に SWE-Bench Pro V2（642 問、HARD-51 subset）が公開され、Hugging Face の既定 config が V2 になりました（S42）。本ページの実測と公開値はすべて v1（public 731 問）で、V2 の値とは比較できません。本ハーネスは dataset revision を v1 に固定しているため、今後の実行も 731 問です。

## 出典

- **S1** — [Fugu release](https://sakana.ai/fugu-release/), Sakana AI, 2026-06-22
- **S3** — [Claude Fable 5 & Claude Mythos 5 System Card](https://www-cdn.anthropic.com/2f9323abbcc4abe219577539efe19a623c9ca2bd/Claude%20Fable%205%20%26%20Claude%20Mythos%205%20System%20Card.pdf), Anthropic, 2026-06-09
- **S4** — [Introducing GPT-5.6](https://openai.com/index/gpt-5-6/), OpenAI, 2026-07-09
- **S6** — [Qwen3.8 launch benchmark table](https://qwen.ai/blog?id=qwen3.8), Qwen, 2026-08-03
- **S7** — [GLM-5.2 model card](https://huggingface.co/zai-org/GLM-5.2), Z.ai, 2026-06-16
- **S14** — [Qwen3.8-Flash-Next model card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), Qwen, 2026-08-26
- **S16** — [Qwen3.8-27B model card](https://huggingface.co/Qwen/Qwen3.8-27B), Qwen, 2026-08
- **S17** — [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8), Anthropic, 2026-05-28
- **S18** — [Claude Opus 5 System Card](https://www-cdn.anthropic.com/b514064af1408018e64b1ad24e7d5e75850b4ffd/Claude%20Opus%205%20System%20Card.pdf), Anthropic, 2026-07-24
- **S19** — [Gemini 3.1 Pro model page](https://deepmind.google/models/gemini/pro/), Google DeepMind
- **S21** — [GPT-6 Astra: A new generation of intelligence](https://openai.com/index/gpt-6-astra/), OpenAI（2026-09-05 確認）
- **S25** — [Claude Opus 5.5 System Card](https://www-cdn.anthropic.com/fc1b44717c85dc068bc6ba5024219938094694bd/Claude%20Opus%205.5%20System%20Card.pdf), Anthropic, 2026-09-22（Table 8.1.A p.174。2026-09-30 確認）
- **S26** — [Claude Fable 5.1 & Claude Mythos 5.1 System Card](https://www-cdn.anthropic.com/0339e6a7c5c7b87f5c07798616dc32c215d14235/Claude%20Fable%205.1%20%26%20Claude%20Mythos%205.1%20System%20Card.pdf), Anthropic, 2026-09-01（Table 8.1.A p.167。2026-09-30 確認）
- **S27** — [Claude Sonnet 5.5 System Card](https://www-cdn.anthropic.com/870c8f525702625d2c62fc6dd04c857e3250bec1/Claude%20Sonnet%205.5%20System%20Card.pdf), Anthropic, 2026-09-28（Table 8.1.A p.109。2026-09-30 確認）
- **S28** — [Introducing GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/), OpenAI, 2026-09-22（2026-09-30 確認）
- **S29** — [Introducing GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol/), OpenAI, 2026-09-29（2026-09-30 確認）
- **S30** — [Introducing Grok 4.7](https://x.ai/news/grok-4-7), SpaceXAI, 2026-09-21（2026-09-30 確認）
- **S31** — [DeepSeek-V4.1-Flash model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash), DeepSeek, 2026-09-10（2026-09-30 確認）
- **S32** — [Gemini 3.8 Flash model card](https://deepmind.google/models/model-cards/gemini-3-8-flash/), Google DeepMind, 2026-09-02（2026-09-30 確認）
- **S33** — [Claude Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5), Anthropic, 2026-10-07（2026-10-11 確認）
- **S34** — [Atria-Dawn-Preview](https://github.com/atria-asi/Atria-Dawn-Preview), Shanghai AI Laboratory（README の評価表。2026-10-11 確認）
- **S35** — [Hy4 preview](https://github.com/Tencent-Hunyuan/Hy4-preview), Tencent Hunyuan, 2026-08-28（`assets/benchmark-appendix.jpg`。2026-10-11 確認）
- **S37** — [Gemini 3.6 Flash Model evaluation](https://storage.googleapis.com/deepmind-media/gemini/gemini_3-6_flash_model_evaluation.pdf), Google DeepMind, 2026-07（2026-10-11 確認）
- **S38** — [Gemini 3.5 Flash Model evaluation](https://storage.googleapis.com/deepmind-media/gemini/gemini_3-5_flash_model_evaluation.pdf), Google DeepMind, 2026-05（2026-10-11 確認）
- **S42** — [SWE-Bench Pro README](https://github.com/scaleapi/SWE-bench_Pro-os), Scale AI（2026-09-22 の V2 公開告知。2026-10-11 確認）

[S1]: https://sakana.ai/fugu-release/
[S3]: https://www-cdn.anthropic.com/2f9323abbcc4abe219577539efe19a623c9ca2bd/Claude%20Fable%205%20%26%20Claude%20Mythos%205%20System%20Card.pdf
[S4]: https://openai.com/index/gpt-5-6/
[S6]: https://qwen.ai/blog?id=qwen3.8
[S7]: https://huggingface.co/zai-org/GLM-5.2
[S14]: https://huggingface.co/Qwen/Qwen3.8-Flash-Next
[S16]: https://huggingface.co/Qwen/Qwen3.8-27B
[S17]: https://www.anthropic.com/news/claude-opus-4-8
[S18]: https://www-cdn.anthropic.com/b514064af1408018e64b1ad24e7d5e75850b4ffd/Claude%20Opus%205%20System%20Card.pdf
[S19]: https://deepmind.google/models/gemini/pro/
[S21]: https://openai.com/index/gpt-6-astra/
[S25]: https://www-cdn.anthropic.com/fc1b44717c85dc068bc6ba5024219938094694bd/Claude%20Opus%205.5%20System%20Card.pdf
[S26]: https://www-cdn.anthropic.com/0339e6a7c5c7b87f5c07798616dc32c215d14235/Claude%20Fable%205.1%20%26%20Claude%20Mythos%205.1%20System%20Card.pdf
[S27]: https://www-cdn.anthropic.com/870c8f525702625d2c62fc6dd04c857e3250bec1/Claude%20Sonnet%205.5%20System%20Card.pdf
[S28]: https://openai.com/index/introducing-gpt-6-sol-and-luna/
[S29]: https://openai.com/index/introducing-gpt-6-1-sol/
[S30]: https://x.ai/news/grok-4-7
[S31]: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash
[S32]: https://deepmind.google/models/model-cards/gemini-3-8-flash/
[S33]: https://www.anthropic.com/claude-haiku-5-5
[S34]: https://github.com/atria-asi/Atria-Dawn-Preview
[S35]: https://github.com/Tencent-Hunyuan/Hy4-preview
[S37]: https://storage.googleapis.com/deepmind-media/gemini/gemini_3-6_flash_model_evaluation.pdf
[S38]: https://storage.googleapis.com/deepmind-media/gemini/gemini_3-5_flash_model_evaluation.pdf
[S42]: https://github.com/scaleapi/SWE-bench_Pro-os
