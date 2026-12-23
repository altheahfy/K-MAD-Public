# Standing Core 4B — Manual K-MAD Actual

> 当時の保存資料の公開用複製。編集 2026-12-23。省略・参照先変更は本文と[来歴](PROVENANCE.md)を参照。


Date: 2026-10-08。作成者: Codex。Status: ACTUAL SUBMITTED / INDEPENDENT B-CHECK PENDING。

対象はPR Runtime Layer A K-MAD / Standing Core 4BのPersistent Invariant Coverage / Invalidation-triggered Re-evaluation。［内部連絡ID省略］とOperator直接依頼に基づく実装後の事実記録。手作業Outcomeにcanonical IDを付与せず、data/control-plane.jsonへのActual登録ではない。以下のtest PASSは実行結果、独立実装再レビューPASSはI1–I3の閉鎖であり、AC全体の充足・B-check・Completionを認定しない。

［公開範囲外の箇所を省略］

## 3. 実際に実行された検証

証跡略称: E0 = ［内部パス省略］、E1 = 同folderの［内部パス省略］。以下は既存実測の提出であり、Actual作成時にテストを再実行していない。今回行ったのはexact実装・E1 evidence hashes・独立再レビューhash・本番bytesの照合と文書作成。

| 実行主体・時点 | 実行内容 | 実測とevidence |
|---|---|---|
| Codex 初回 | verify-standing-core-coverage.ps1 / regression / restart / Node UI | 122 checks、27 groups、restart、UI 3 groups PASS。E0 coverage-test.log / regression-test.log / restart-test.log / ui-test.log。初回実装の履歴であり最終修正の代用にしない |
| Codex 修正後 PS5.1 | verify-standing-core-coverage.ps1 -EvidenceDirectory E1 | 158 checks PASS。E1 coverage.log、各case JSON |
| Codex 修正後 | verify-standing-core-repair-comparison.ps1 | 同一A2/Bで旧PLAN=True、新PLAN=False。E1 comparison.log。旧コードは比較専用control-plane-before.ps1 |
| Codex 修正後 PS5.1.26100.9444 / PS7.6.5 | verify-standing-core-compatibility.ps1 -EvidenceDirectory E1 | 別process読込、projection、cutoff、write/read roundtrip、UTC型、5種不正時刻拒否PASS。E1 ps51.log / ps7.log / roundtrip-5.json / roundtrip-7.json |
| Codex 修正後 PS5.1 | verify-control-plane-runtime.ps1 -EvidenceDirectory E1 | HTTPを含む27 groups PASS。E1 regression.log。隔離fixtureおよび本番read-only確認 |
| claude-code 限定再レビュー | 別隔離コピーでcoverage / restart / compatibility / cross-edition / HTTP regression / UI / 独自A2,B probes | 158、restart、PS5.1/PS7.6.6、PS7→PS5.1読取、27、3 groups PASS、A2/BはPLAN=False。独立再レビュー文書と［内部連絡ID省略］によるReviewer報告。Codex自身の再実行とは区別 |

［公開範囲外の箇所を省略］

## 4. AC / TP対応とcontrolled proofの限界

全行は実装・観測の対応でありAC受入PASS欄ではない。B-checkが固定AC/Testの要求に対する十分性を判断する。

| AC | TP | 実装・観測と証跡（E1） | 未証明／B-check論点 |
|---|---|---|---|
| AC01 | TP01,12 | 永続coverage、10 attestations、再読/cutoff。baseline-fixed.json、F2-complete.json、ps51/ps7.log | 合成対象の保存・復元。実環境全機構のcoverageは主張しない |
| AC02 | TP01,03,12 | applicabilityとcurrentness、非適用/UNKNOWN分離。coverage.log、I1-A2-tail-unknown.json、I1-B-unclassified.json | basisと現実の意味関係はReviewer判断が前提 |
| AC03 | TP02 | 同じattestation IDのREUSE、件数不変、新decisionのみで再評価しない。coverage.log、baseline-fixed.json | 自動materiality推論の証明ではない |
| AC04 | TP03,10 | IMPLEMENTATION noticeとAFFECTEDで限定失効、旧PASS非継承。material-IMPLEMENTATION.json、F2-complete.json | 代表fixtureでの関係指定。実code変更の意味十分性は別判定 |
| AC05 | TP04a,04b,10 | DEPENDENCY/RUNTIMEを独立baselineで実行。material-DEPENDENCY.json、material-RUNTIME.json | N1: 実dependency/runtime条件固有のbefore/afterや意味的因果は未証明 |
| AC06 | TP05,06,07,10 | RESPONSIBILITY/DEPENDENCY_RELATION/NEW_DEPENDENCY各失効。各material-*.json | N1: 各category固有の責任・依存変更の意味的証明は未充足と区別 |
| AC07 | TP08a,08b,10 | self-failure.json、related-failure.json、material-FAILURE.jsonのaffected set | 実障害発生・そのmaterialityの再現ではなく明示関係による処理 |
| AC08 | TP09a,09b,09c,10 | material-RULE/INTERPRETATION/AUTHORITY.json。Rule例外拒否I2-E-rule-override.json | 仮想stimulus。本番Rule/authority変更なし。意味的差分の十分性はN1 |
| AC09 | TP03–10 | 各categoryでaffected失効とM1非影響Rule/M2維持を別assert。shared-dependency.json、coverage.log | 共有依存を含む指定集合の正確性。集合そのものの意味妥当性はReviewer依存 |
| AC10 | TP11a–d | nonmaterial-*.txt変更、TP11-*.json、AC10-unaffected.json。同ID再利用、notice pending→UNAFFECTED回復 | N2: noticeなしはwatcher不在の確認。非material一般分類能力を証明しない |

［公開範囲外の箇所を省略］

| AC12 | TP01,02,12,13 | exact bindings、5 Rules、authority拒否、v1互換/隔離migration。migration-paused.json、coverage.log、regression.log、F3-resolved.json | canonical移行/本番受入未実施。actor文字列は本人・独立性の技術的証明ではない |

TP03追加観測UとF3では関係不明をholdし、無関係pairや保存済みDecisionとの区別を観測した。F1はhistory二field参照とcutoff、F2はplanned support/新実装評価分離、F3は未scope admission停止を検証した。

TP04–TP09のcategory-labelled fixturesは明示Reviewer判断下のconfigured invalidation / affected-scope mechanicsを証明する。category名を変えた成功を、各現実事象のmateriality、依存理由、意味差分の実証へ読み替えない。固定TestのE要件を満たすcontrolled proofとして十分かは独立B-checkへ残す。


［公開範囲外の箇所を省略］


- N1: category固有のmateriality semanticsは上記のとおり。B-checkで証拠充足性を判断する。
- N2: TP11 no-noticeはwatcher不在の確認にとどまる。Operator AC10解釈に従いpotential-impact notice中の限定holdと、UNAFFECTED後の同ID再利用を別観測とする。
- N3: packet locatorはrepository内の広い範囲を許容する。editable shared document等の変化はdigest不一致でfail-closeするが、可用性は版付き専用evidence運用に依存する。
- N4: 新code deployから明示migrationまでversion1はread-onlyとなり、pauseを含むLayer A mutationが止まる。後続の承認済みdeploy/migration計画で扱う。
- N5: 約9MB（初回Reviewer観測約9.2MB）のstateをwrite前に再parseし、GETごとにpacket hashを計算する。性能保証・負荷試験の完了は主張しない。
- PS7はtimestamp表記を正規化する。値の相互互換は検証済みだが、canonical writeは本番と同じPS5.1を推奨する。
- UIはNodeのprojection/export検証であり、人が操作する本番ブラウザ実働試験ではない。逐次writer・trusted local operation・Reviewer意味判断を前提とする。

［公開範囲外の箇所を省略］

## 7. B-check R1 evidence-repair addendum — 2026-10-08

初回独立B-check（B_CHECK_STANDING_CORE_4B.md）はREPAIR_REQUIRED。AC01/02/03/10/11/12はPASS、AC04–AC09はTP03–TP10のbasis・差分・理由・事前期待の不足により修正要求となった。前節のN1を単なる許容限界として扱わず、このR1 blockerとして修正証拠を提出する。初回レビュー／旧証拠／本書の前段は保持する。

［内部連絡ID省略］に従い、［内部パス省略］にcase固有の12 controlled fixturesを作成した。最終347 checks PASS（事前hash48を含む）。各caseにexpected-proof.json、stimulus.json、implementation-before/after.ps1、baseline-state.json、bound-expectations.json、witness.json、notice-input.json、review-input.json、state.json、result.jsonがある。事前期待のexact IDsはstimulus前に固定し、全10pairの期待／実測と理由を保存した。共有D2についてM1/M2双方のbasisを明記し、2pair失効と8pair維持を確認した。

対応はTP03→AC04/09、TP04a/b→AC05/09、TP05/06/07→AC06/09、TP08a/b→AC07/09、TP09a/b/c→AC08/09。各caseの非影響対照とTP10-sharedはAC09/TP10。詳細なbefore/after、hash、実行コマンド、失敗・再実行履歴は同folderのVERIFICATION.json/run.log/run-result.jsonと同階層文書B_CHECK_EVIDENCE_REPAIR_REPORT.mdを参照する。

［公開範囲外の箇所を省略］
