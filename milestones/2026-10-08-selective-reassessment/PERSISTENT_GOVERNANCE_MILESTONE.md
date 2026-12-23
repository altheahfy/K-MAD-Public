# K-MAD Persistent Governance State Established

> 保存記録 2026-10-08。公開用複製の編集日 2026-12-23。原文を保持し、省略箇所を本文に示しています。

**Milestone:** K-MADが「時点審査」から「承認根拠の継続管理」へ進んだ時点

**Date:** 2026-10-08 (Asia/Tokyo)

**Tag:** `k-mad-persistent-governance-state-established`

## 一言で言うと

**K-MADが、PASSを記録する仕組みから、PASSの根拠の寿命を管理する仕組みへ進化した。**

PR Runtime Layer A K-MAD / Standing Core 4Bに、mechanism × Rule単位のpersistent invariant coverage、material changeによるselective invalidation、必要範囲だけのre-evaluation、replacementによるrecoveryが成立した。

これは単なるStanding Coreの機能追加ではない。従来はPLAN／COMPLETIONのcheckpointでDefault 5 Rulesを「その時点で」判定していた。今回からは、何を、どのRuleについて、どのbasis・evidenceで判断したかを持続的に保持し、そのbasisにmaterialな変化が起きたときだけ、影響する判断を失効・再評価できる。

## 何が変わったか

今回成立した中心能力は次のとおり。

- **Persistent coverage** — material mechanism × Default Ruleのattestationを既存Standing Core canonical state内に保持する。
- **Explicit basis/currentness** — applicability、material basis、result、evidence、currentness、invalidation reasonを区別する。
- **Selective invalidation** — change noticeと独立Reviewer判断から、AFFECTEDだけを失効させ、UNAFFECTEDは維持する。UNKNOWNはfail-closeする。
- **Re-use / re-evaluation / recovery** — 変化していないattestationはREUSEし、失効したものだけNEW replacementとして再評価・回復する。
- **History without duplication** — coverageをhistory snapshotへ累積deep-copyせず、revision cutoffから過去状態を再構成する。
- **Checkpoint integration** — persistent coverageを既存PLAN／COMPLETIONのDefault 5 Rules判定とadmissionへ接続する。
- **Planned-change continuity** — exact FIX済みExecution内の予定変更は、厳密なscope確認のもとでPLAN commitmentを壊さず、実装後COMPLETIONへ進める。
- **Unscoped fail-close** — materialityのscopeが未確定のnoticeがある間、新しいOperator admissionを止めるが、無関係な既存attestationを一括失効しない。

自動materiality classifier、universal dependency graph、第6Rule、別attestation ledger、全writer mutex/CAS、watcherは導入していない。materialityの意味判断はReviewerの責任として残した。

## なぜmilestoneなのか

重要なのは、K-MADの統治対象が「現在のcheckpoint」だけではなくなったことである。

以前のモデルは概念的には、

```text
Plan / Completion
→ Default 5 Rulesを評価
→ PASS / FAIL
```

だった。

今回以降は、

```text
mechanism × Rule
→ basis / evidence / resultを持続保持
→ material change
→ affected scopeを特定
→ selective invalidation
→ 必要部分だけ再評価
→ recovery
→ checkpointで最終composition判断
```

となる。

つまり、**point-in-time governanceからpersistent governance stateへのversion boundary**である。

## K-MADによるK-MAD自身の改修

この変更は、脳内手作業K-MADを使ってK-MAD自身のgovernance機構を改修する形で進めた。

```text
Outcome
→ PLAN / AC / Test Plan
→ Standing Core PLAN evaluation
→ Operator FIX
→ Design
→ Independent Design Review
→ Implementation
→ Independent Implementation Review
→ Actual
→ Independent B-check
→ evidence repair / re-B-check
→ Standing Core COMPLETION evaluation
→ Operator COMPLETE
```

単なる儀式ではなく、途中で実際に停止・修正が発生した。

- Design reviewでF1–F3を検出し、history duplication、planned-change continuity、unscoped admissionを修正。
- Implementation reviewでI1–I3を検出し、F2例外のfail-open、negative proof不足、PowerShell 7互換を修正。
- B-checkでは、category名だけを変えたfixtureを証拠として認めず、AC04–AC09をREPAIR_REQUIREDにした。
- evidence repairでは、case固有のmaterialBasis、before/after、事前affected/nonaffected集合、Reviewer relation reasonを固定し直し、12 cases / 347 checksで再実証。
- re-B-checkでAC01–AC12がすべてPASS。
- COMPLETIONではDefault 5 Rulesが5/5 PASS。
- OperatorがCOMPLETEを承認。

K-MADのruleが、K-MAD自身の改修品質を実際に変えたdogfooding実績である。

## 過去milestoneとの連続性

このmilestoneは、AI_WORKSPACE内の過去のK-MAD milestonesの延長に位置づく。

- `meta-development-environment-v1` — K-MADの外部Meta Development Environmentが成立し、最初の一周が完了。
- `concept-drift-prevention-first-adversarial-proof` — 意図的semantic violationをStanding Coreがend-to-endで初めて阻止。
- ［内部パス省略］ — 未修正の既存driftを実運用経路で検出しfail-closeした現実を保存。
- `k-mad-phase1-operational-governance-established` — operational governance loopのPhase 1成立。
- **今回** — 既存判断の根拠を持続管理し、material changeに応じて選択的に失効・再評価するpersistent governance stateが成立。

## 完成の意味と境界

このmilestoneで完成したのは、**repository上のStanding Core 4B hardening capabilityと、そのcontrolled proof／acceptance evidence**である。

PR Runtimeの稼働中Layer Aは、milestone時点ではまだ旧code / version 1 stateのままである。

したがって、次は別gateで扱う。

- new codeのproduction deploy
- ［内部パス省略］ のversion 1 → version 2明示migration
- live server restart / activation
- Layer B ［内部の作業識別子省略］の再開
- 必要なMatrix feedback

特に、new code deploy後からmigration完了までversion 1 stateがread-onlyになるため、このdeploy→migration windowは後続計画で必ず明示的に制御する。

このmilestoneは「本番で新4Bが稼働した」という記録ではない。**K-MADのgovernance modelの新しい世代が、実装・controlled proof・独立受入を通過して成立した記録**である。


> ［公開用複製で省略：内部の状態・根拠索引・実装ファイルの案内］

## 当時の独立再B-check

> 公開用に2026-12-23追記。当時の原文の後に参考資料を案内しています。

- [限定再審査の試験条件と判定](B_CHECK_REREVIEW_STANDING_CORE_4B.md)
