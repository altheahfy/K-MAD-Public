# 審査後に目標が変わっても旧版で承認させない

[English](README.en.md) · 2026-12-20 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

独立レビュー合格から本人承認までに変更が入った場合、対象版の違いを扱えるかを調べた。

## 条件と手順

隔離した一時プロジェクトでレビュー合格と承認入力を模擬。変更なし、無関係な連絡、対象の開発目標改訂の3条件を別々に比較した。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 3条件を同じ起点から比較。承認拒否は対象改訂の条件だけ | [VERSION_COMPARISON_RECORD.md](VERSION_COMPARISON_RECORD.md#比較結果) |
| 12月5日に確定したPlan R3第5版のP3 | [VERSION_BINDING_SOURCE_EXCERPT.md](VERSION_BINDING_SOURCE_EXCERPT.md) |
| 既存の技術解説と再評価による復帰 | [CASE_03_ORIGINAL.md](CASE_03_ORIGINAL.md#拒否された後新版を承認できたか) |

## 確認範囲

各条件1回の自動比較で、独立AIの判断能力を測る試験ではない。無関係な変更の全種類を検証したわけではない。

## 関連する保存資料

- [CASE_03_ORIGINAL.en.md](CASE_03_ORIGINAL.en.md)（英語原文）
- [03-version.json](03-version.json)（英語原文）
