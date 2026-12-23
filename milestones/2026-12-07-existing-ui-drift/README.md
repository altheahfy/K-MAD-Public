# 設計・実装・試験が揃っていても既存画面から逸脱

[English](README.en.md) · 2026-12-07 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

既存画面を維持したまま、新しい提出・評価・照合の仕組みを接続する開発だった。

## 条件と手順

実際には新しい画面で機能を再現する設計に変わった。実装・試験はその設計に沿い、レビューを通過した。12月7日に本人が画面の違いを再び見つけた。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 維持対象、別画面への変質、本人の観測を時系列で比較 | [REPEATED_UI_DRIFT_MILESTONE_2026-12-07.md](REPEATED_UI_DRIFT_MILESTONE_2026-12-07.md#何が起きたか) |
| 当初の退行調査、再接続の設計、実装レビューが裏付ける範囲 | [REPEATED_UI_DRIFT_EVIDENCE_2026-12-07.md](REPEATED_UI_DRIFT_EVIDENCE_2026-12-07.md) |

## 確認範囲

本人が発見した要求逸脱。Standing Coreが検出した試験とは異なる。過去の隔離観測で画面案内に反例があり、承認が実際に通ったという観測はない。

## 関連する保存資料

- [UI_REGRESSION_OBSERVATION.md](UI_REGRESSION_OBSERVATION.md)
- [UI_APPROACH_OBSERVATION.md](UI_APPROACH_OBSERVATION.md)
