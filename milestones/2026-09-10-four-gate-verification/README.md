# 4種類の検証がどこで進行を阻止したか

[English](README.en.md) · 2026-09-10 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

異なる責務を持つ四つの検証が、対象とする不適合だけを検出し、復元後に適切な状態へ戻るかを調べた。

## 条件と手順

当時の開発環境の隔離コピーで一件ずつ試験した。開発者が結果を目視した試験と、その後の画像付き自動再試験は別々に記録した。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 4件それぞれの検出、進行への効果、復元結果 | [FOUR_GATE_MANUAL_PROOF.md](FOUR_GATE_MANUAL_PROOF.md#rule--violation--observation--gate-judgment--enforcement--recovery)（英語原文） |
| 自動再試験の最終状態。3件はPASS、意味照合はREVIEW_REQUIRED | [FOUR_GATE_AUTOMATED_REPLAY.md](FOUR_GATE_AUTOMATED_REPLAY.md#final-restoration)（英語原文） |

## 確認範囲

復帰は全件PASSを意味しない。統治、動作、強制保護の3件がPASS、SRR（意味と実態の照合）は再評価が必要な状態に戻った。全ケースで本人承認を操作したという記録はない。

## 関連する保存資料

- [AUTOMATED_REPLAY_IMAGE.md](AUTOMATED_REPLAY_IMAGE.md)
