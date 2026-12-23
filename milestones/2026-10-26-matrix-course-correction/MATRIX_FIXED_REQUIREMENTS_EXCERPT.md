# Strategic Matrix — 2026年10月26日の判断で照合した固定要件

2026年10月26日のマイルストーンが参照した版から、O3〜O6の表を原文で掲載。編集 2026-12-23。表は要件であり、当日の実装済み機能を示すものではありません。

| Process | Input | Responsibility | Output | 境界 |
|---|---|---|---|---|
| O3 Target Observation | active Cell、Target Productの実態（repository・runtime・test結果等）、observer、O7からの再観測要求（r2.1） | Target Productの実態を観測し、観測対象・出所・時点を伴う証拠としてCellへ帰属させる | Cellへ帰属したevidence（判定ではない。agent提出分はclaim／proposed evidence、r2.2） | 前: O2（またはO7の再観測要求）。後: O4が判定し、確定の時点で根拠のclaimをadmitする。O7はCell証拠としてこのevidenceを使う。**O3はstatusを決めず、claimをaccepted factにしない** |
| O4 Assessment Determination | Cell定義、O3のevidence、product-specific evaluation、既存assessment record | 各active Cellの意味的評価とassessment提案を受け、Operatorが承認したhost操作によってcanonical assessment（achieved/gap/unassessed）を確定する | current canonical assessment records | 前: O3。後: O5が集合として解釈する。**O4は次のOutcomeを決めない** |
| O5 Gap Cognition | current Definition・canonical assessment集合 | gap・依存関係・bottleneck・優先度を導出し、Matrix上の根拠を伴うOutcome候補を形成する | gap view、Outcome候補（どちらもauthorityではない） | 前: O4。後: O6でOperatorが決定する。**O5はOutcomeを成立させない** |
| O6 Outcome Establishment | O5のOutcome候補、Operatorの戦略判断 | Operatorの決定によってcanonical Outcome authority（identity・revision・Matrix上のorigin・scope・deferred）を成立させ、先行Outcomeとの置き換え・取消し、および根拠変化後のreaffirmationを管理する。成立時のMatrix上のorigin・Definition binding・参照assessmentとそのrevision・関連Target realityは、この決定のprovenanceとして固定される。**Panelはこのcanonical Outcome authorityのcurrent governed cognitionを反映するものであり、Outcome authorityそのものではない** | current canonical Outcome authority（basis reviewが必要な状態を含む） | 前: O5。後: O7はこのOutcomeの特定revisionに基づいて実行基礎を作る。**validityとbasis currency（r2.2）**: assessment等の変化だけではOutcome authorityは失効しない（失効はOperatorによる置き換え・取消し、または将来Normativeに明示されるinvalidating conditionのみ）。根拠の変化を検出した場合はbasis reviewが必要な状態として示し、O7での固定の前にOperatorのreaffirmationまたはreplacementを要する。**O6は実行計画を決めない** |

[当時のマイルストーン](MATRIX_GAP_COURSE_CORRECTION_MILESTONE.md) · [根拠索引](MATRIX_GAP_EVIDENCE_INDEX.md)

## 同じ記録の参照先

> 公開用に2026-12-23追記。当時の原文の後に参考資料を案内しています。

- [マイルストーン](MATRIX_GAP_COURSE_CORRECTION_MILESTONE.md)
