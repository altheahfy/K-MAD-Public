# 同じRuleの保持・失効・回復の記録

> 保存記録からの抽出・照合。編集 2026-12-23。記載の試験は当時の観測です。

M1は変更の影響を受ける試験対象、M2は無関係な対照。規則SC-OUTCOMEは、実際の結果が採用した目的に合うかを確認する。

| 同じ対象に対する保存状態 | 変更対象 M1 | 非影響対照 M2 |
| --- | --- | --- |
| 共通基準 | PASS / CURRENT | PASS / CURRENT |
| 実装の影響判定後 | PASS / INVALIDATED | PASS / CURRENT |
| 限定再評価後 | PASS / CURRENT | PASS / CURRENT |

失効時点のM1は元の判定を履歴に保持し、再評価で置換した。M2は3記録で同じ判定を参照する。値は隔離した過去の比較試験の保存記録。[独立再B-check](B_CHECK_REREVIEW_STANDING_CORE_4B.md)は追加12ケースの別記録。
