# 変更の影響を受けたレビュー結果だけを再審査

[English](README.en.md) · 2026-10-08 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

一度合格した結果の根拠が変わっても、変更と関係のない判定を維持しながら、必要な部分だけ審査し直せるかを調べた。

## 条件と手順

当時のPR Runtimeの開発統治環境の隔離試験。レビュー結果に関連付けた根拠への変更を分類して、失効対象と非影響対照を照合した。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 10月8日のマイルストーン本文と完成範囲 | [PERSISTENT_GOVERNANCE_MILESTONE.md](PERSISTENT_GOVERNANCE_MILESTONE.md#完成の意味と境界) |
| 同じ対象で変更前→失効→再評価→回復、対照は維持 | [SCOPED_REVIEW_WITNESS.md](SCOPED_REVIEW_WITNESS.md) |
| 最初のB-checkから追加証拠を経た独立再B-check | [B_CHECK_REREVIEW_STANDING_CORE_4B.md](B_CHECK_REREVIEW_STANDING_CORE_4B.md#判定-passac04ac09) |

## 確認範囲

指定された関係に沿う処理を隔離条件で確認した。当時の稼働中環境への移行や、影響範囲を自動発見することは別の作業だった。

## 関連する保存資料

- [ACTUAL_STANDING_CORE_4B.md](ACTUAL_STANDING_CORE_4B.md)
- [HISTORICAL_STATE.md](HISTORICAL_STATE.md)
- [HISTORICAL_EVIDENCE_INDEX.md](HISTORICAL_EVIDENCE_INDEX.md)
