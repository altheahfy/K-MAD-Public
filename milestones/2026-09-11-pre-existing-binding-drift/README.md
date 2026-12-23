# 既存の検査対象のずれを発見

[English](README.en.md) · 2026-09-11 JST · [資料の来歴と公開加工](PROVENANCE.md#日本語)

## 目的

開発完了に使う検証を実システムにつないだ際、既存コードが現行の検査対象を正しく参照しているかを確認した。

## 条件と手順

修正前の実環境観測とGit履歴を照合。先行する開発対象の名前が検査コードに残り、現在の対象と一致していなかった。

## 観測と結果

| 確認できること | 根拠 |
| --- | --- |
| 修正前のKernel FAILと照合不能の判定 | [KERNEL_PRE_REPAIR_EVALUATION.md](KERNEL_PRE_REPAIR_EVALUATION.md) |
| 既存の不一致であることを示すGit来歴 | [PRE_EXISTING_DRIFT_PROVENANCE.md](PRE_EXISTING_DRIFT_PROVENANCE.md#2-this-predates-todays-implementation--git-evidence)（英語原文） |
| 修正前の画面 | [OBSERVATION_IMAGE.md](OBSERVATION_IMAGE.md) |

## 確認範囲

意図して違反を仕込んだ9月7日の試験とは別の観測。ここで示すのは修正前の検出と進行を許可しなかった状態。

## 関連する保存資料

- [KERNEL_PRE_REPAIR_EVALUATION.json](KERNEL_PRE_REPAIR_EVALUATION.json)（英語原文）
