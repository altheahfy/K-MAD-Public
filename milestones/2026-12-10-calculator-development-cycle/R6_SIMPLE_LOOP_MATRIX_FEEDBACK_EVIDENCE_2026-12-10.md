# R6正常系一巡・Matrix Feedbackの証拠台帳

> 当時の保存資料の公開用複製。編集 2026-12-23。省略・参照先変更は本文と[来歴](PROVENANCE.md)を参照。

日付：2026-12-10
区分：内部証拠索引

[マイルストーン本文](R6_SIMPLE_LOOP_MATRIX_FEEDBACK_MILESTONE_2026-12-10.md)

## 出所と照合範囲

本台帳は dot が Windows の保存済み原典を読取り専用で照合した結果に基づく。Target の稼働再試験は行っていない。

- 本人の保存方針確認［元の参照先省略］
- 保存依頼 READY@1［元の参照先省略］

正式記録時刻と、本人・作者・戦略担当の報告時刻は別である。下表の時刻はJSTの正式記録時刻を示す。

## 対象と物理SHA-256

対象パス：
`［ローカルパス省略］

- documentId：`［内部ID省略］`
- Project：`［内部ID省略］`
- 文書revision：73
- 文書物理SHA-256：`［内部指紋省略］`
- dot確認前後で同一。

| 対象 | revision | 物理SHA-256 |
|---|---:|---|
| common manifest | 69 | ［内部指紋省略］ |
| 直前common manifest | 68 | ［内部指紋省略］ |
| Target/index.html | — | ［内部指紋省略］ |

dotは各Refに対応する保存blobを照合し、物理SHAがblob名と一致することを確認した。下表の論理Ref digestは物理blob SHAとは別である。論理digestを個別の物理blob SHAとして扱わない。

## 正式Refと論理digest

| 種別 | Ref | 論理digest | 正式記録時刻（JST） |
|---|---|---|---|
| Outcome | ［内部ID省略］@1 | ［内部指紋省略］ | — |
| Outcome確立決定 | ［内部ID省略］@1 | ［内部指紋省略］ | 12/9 22:46:24 |
| Plan承認 | ［内部ID省略］@1 | ［内部指紋省略］ | 12/9 23:07:15 |
| Design承認 | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 09:09:19 |
| Implementation独立PASS | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 09:27:46 |
| Implementation承認 | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 09:36:32 |
| Completion独立PASS | ［内部ID省略］@2 | ［内部指紋省略］ | 12/10 09:55:39 |
| Completion本人確認済approve | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 09:58:33.238596 |
| Feedback独立PASS | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 10:15:57 |
| Feedback本人確認済approve | ［内部ID省略］@1 | ［内部指紋省略］ | 12/10 10:17:37.255299 |

Implementation独立評価ではrole=reviewer、usableForClearance=trueを確認した。独立PASSと本人承認は別の記録である。

## Matrix Feedbackの前後

Matrix：
- Ref：`［内部ID省略］@1`
- 論理digest：`［内部指紋省略］`
- 前後同一。

Assessment：
- ID：`［内部ID省略］`
- revision 2 digest：`［内部指紋省略］`
- revision 3 digest：`［内部指紋省略］`
- 新AssessmentのdecisionRefはFeedback本人確認済approveと一致。

| セル | 更新前 | 更新後 |
|---|---|---|
| C1×O1 | gap rev1 | achieved rev2 |
| C1×O2 | gap rev1 | achieved rev2 |
| C1×O3 | gap rev1 | achieved rev2 |
| C2×O1 | gap rev1 | achieved rev2 |
| C2×O2 | gap rev1 | achieved rev2 |
| C2×O3 | gap rev1 | achieved rev2 |

## 証拠の限界と別途確認

1. Feedback後のCompletion／Feedback current=falseは、本人が戦略担当へ共有した作者観測。保存判断は現在のmanifestに残存するが、実行時判定・UI・次Outcomeへの影響は未確定。決定取消、再承認要求、修復完了とは認定しない。
2. 次Outcomeは未着手との報告。次の採用対象・開始を確定しない。
3. Target/index.htmlは物理ハッシュ確認までで、この資料保存時に稼働再試験はしていない。
4. Planの具体的な機構・責務・データ加工／格納／利用と後段Standing Coreの実質照合は、公開前の別件調査・適正化方針。欠落・原因・改修方式は未確定。
5. 今回はR6共通方式修復後の小題材の通常系。11/20の先行実Target例、ファイル一覧アプリ、外側Governor R6、T11/T12、公開ツールr2実AI受入、ローンチ判断とは別。
6. 開発経緯の回顧・教訓は本人の解釈として本文に分離した。個々の正式Refからその解釈全体が証明されたとは扱わない。

本台帳は既存記録の索引であり、正本、承認、評価、試験結果を変更する権限を持たない。
