# 独立レビューが読書記録の保存リスクを発見

[English](README.en.md) · 2026-11-14 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

Windowsの読書記録アプリで、同じ保存先を二つの起動から書き換えないという計画上の保証を確認した。

## 条件と手順

初回実装を独立レビュアーが照合し、二重起動条件で待受けが成立することを再現。修正前の観測、修正後の試験、独立再評価、本人承認を別々に追う。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 初回の技術評価・SC-OUTCOMEのFAILと差戻し | [INITIAL_REVIEW_AND_COMPARISON.md](INITIAL_REVIEW_AND_COMPARISON.md#最初の独立判定) |
| 後日の26件の集計、追加4件の条件と旧方式対照 | [REPAIR_OBSERVATIONS.md](REPAIR_OBSERVATIONS.md#追加試験の観測) |
| 記録の経緯と当時の留保 | [REAL_TARGET_REVIEW_MILESTONE_2026-11-14.md](REAL_TARGET_REVIEW_MILESTONE_2026-11-14.md#残ること) |

## 確認範囲

二重起動による上書きリスクを確認した。実利用での消失は未観測。26件は保存された集計で、全件の個別生ログがあるわけではない。

## 関連する保存資料

- [CASE_01_ORIGINAL.md](CASE_01_ORIGINAL.md)
- [CASE_01_ORIGINAL.en.md](CASE_01_ORIGINAL.en.md)（英語原文）
- [01-review.json](01-review.json)（英語原文）
