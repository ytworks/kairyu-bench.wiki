# kairyu-bench Wiki

最終更新: 2026-10-19

- **[SWE-bench Pro](Benchmark-Results)** — `DeepSeek V4.1 Flash` 実測 90.56%（662/731）、`DeepSeek-V4-Flash-0731` 実測 61.56%（450/731）と `DeepSeek-V4-Flash-Vision-Exp` 実測 55.13%（403/731）、`kairyu-auto-max` 実測値を、他モデルの公開値と比較しています。公開値には Opus 5.5（89.9%）などの 2026年9月公開モデルと、2026-10-11 に追加した Hy4 preview・Atria-Dawn-Preview・Gemini 3.6 / 3.5 Flash を含みます。SWE-Bench Pro V2（642問）は別セットとして扱っています。
- **[公開モデルのベンチマーク比較](https://github.com/ytworks/kairyu-bench/blob/main/docs/model-comparison.md)** — ベンチマーク別の公開スコア、評価条件、一次ソースをまとめています。2026-10-11 に Haiku 5.5・Atria-Dawn-Preview・Hy4 preview を追加して 48 モデルになり、Gemini Flash 各版と GLM-5.3 Flash の空欄も埋めました。保留した値は[照合記録](https://github.com/ytworks/kairyu-bench/blob/main/docs/sources/public-results-audit-20261011.md)にあります。

- **[DeepSWEのモデル比較](DeepSWE-Comparison)** — Kairyu経由の実測5構成（DeepSeek V4.1 Flash 6GPU max 75.22%（85/113）、DeepSeek V4.1 Flash 1017 6GPU max 69.91%（79/113）、GLM-5.3-Flash 6GPU max 63.72%（72/113）、DeepSeek V4.1 Flash 8GPU high と DeepSeek+Quyet 8GPU high 59.29%（67/113））を、他モデルの公開値や提供元の自己報告値と比較しています。APIコール数（L3・L1）、ツールコール数、入力・出力トークン（本文・thinking）、時間を構成ごとに載せ、採点に関する既知の報告（#105・#107）も記載しています。
