# K-MAD Meta Development Environment v1

> 保存記録 2026-09-05。公開用複製の編集日 2026-12-23。原文を保持し、省略箇所を本文に示しています。

**Milestone:** 開発のためのK-MAD_Meta環境完成時点

**Date:** 2026-09-05 (Asia/Tokyo)

**Tag:** `meta-development-environment-v1`

## 一言で言うと

**K-MADが成立し、実際に一周した。**

AI Agentと非エンジニアのOperatorが、長期開発で認知を失わず、必要な判断だけを人間に残しながら開発を継続するための外部Meta Development Environmentが完成した。これはAI_WORKSPACE本体そのものではなく、これからAI_WORKSPACE本体を開発するための環境である。

## なぜMeta環境が必要だったか

大規模・長期のAI開発では、個々のAgentが高性能でも、全体像、現在地、Current Outcome、承認済みPlan、実装結果、未解決Gapが会話や世代交代の中でずれる。単に強いAgentを使うだけでは、この認知Driftは解消しない。

K-MADは、AIを細かいworkflowで拘束するのではなく、現在知るべき事実を少数のcurrent authorityから即座に読めるようにし、重大な要求・禁止境界だけを独立検証する。その実践環境をAI_WORKSPACE本体より先に外側へ作ることで、AI_WORKSPACE自身の開発をK-MADで進められるようにした。

## 完成したもの

External Meta Development Environmentは、同じLayer A development loopを支える4つの面を持つ。

- **Strategic Matrix** — AI_WORKSPACEに必要なCapabilityとcurrent reality、Gapを保持する。
- **Cognitive Update Panel** — 今扱うCurrent Outcome、scope、route、deferred事項を示す。
- **Execution / Decision** — Plan、Acceptance Criteria、Test Plan、A-check、Operator Plan Decision、Actual、B-check、Operator Completion Decisionを扱う。
- **Minimum 4Gate Spine** — 既存ruleとのconformanceを、Static、Executable、Semantic、Hard Enforcementの異なる責務で確認する。

この仕組み自体の完成は、`outcome-minimum-4gate-spine@1`で実際に検証された。PlanはOperatorにより実装基準として承認・固定され、実装後にActualが提出され、B-checkがPASSし、OperatorがCompletionを決定した。つまり、説明上のloopではなく、K-MADのloopを使ってK-MADのMeta環境を完成させた。

## Anti-bureaucracy resetで捨てたもの

reset前の発想では、Driftを防ぐためにidentity、receipt、provenance、admission、confirmation、state、registryを重ねる方向へ複雑化しやすかった。reset後は、現在の目的に必要なものを残し、次のような先回りの仕組みをcurrent architectureから外した。

- authority registryや大規模rule registry
- eventごとに増えるreceipt、fingerprint、provenance identity
- projection専用のcanonical stateやledger
- Gateのために作るapproval、workflow、domain lifecycle
- 一度のfailureから一般化した恒久invariant
- 将来必要になるかもしれないgeneric framework
- Legacyに存在するという理由だけでのmechanism再導入

基本traceabilityは、stable ID、revision、timestamp、actor、Git historyで足りるかを先に問う。新しいcontrolには、既存の単純な方法では防げない具体的実害の説明を要求する。基準は「エクセルなら1日で作れる仕組み」である。

## 4Gateをどう単純化したか

4Gateは一つの巨大なGate engineでも、承認workflowでもない。責務を次の4つに限定した。

1. **Governance Gate — Static Conformance**
2. **Behavioral Verification — Executable Conformance**
3. **SRR — Semantic Reality Reconciliation**
4. **Invariant Kernel — Hard Enforcement**

Gateは既存ruleを検証するだけで、新しいrequirement、authority、approval、workflow、state machineを作らない。各Gateは責務に適した時点で使い、全てを一括stageにしない。Hard Enforcementは本当に実害のあるcritical mutation boundaryに限定する。

現在、AI_WORKSPACE product implementationはまだ始まっていない。そのためproduction targetに対するStatic、Executable、Kernelは`NOT_YET_APPLICABLE`、SRRは`REVIEW_REQUIRED`と表示される。これは未完成の隠蔽でもfixture PASSの転用でもなく、現実を正確に示す結果である。実Product pathが現れた時に、その具体的source、test、mutation boundaryへ最小限接続する。

## 現在地

この時点で完成したのは、AI_WORKSPACEを開発するためのExternal Meta Development Environmentである。AI_WORKSPACE product capabilityやLayer B target Productが完成したわけではない。

次は、Strategic Matrixのcurrent realityを再評価し、AI_WORKSPACE本体に対する最初のbounded Product Current Outcomeを選ぶ。そして同じloopを、

```text
Strategic Matrix
→ Current Outcome
→ Plan
→ Design / Implementation
→ Actual / Verification
→ Operator Completion
→ Matrix reassessment
→ Next Outcome
```

として繰り返す。


> ［公開用複製で省略：未公開の個別プロダクト計画］


## Snapshot contents


> ［公開用複製で省略：未配布の内部画面記録］

- [STATE.md](STATE.md) — commit、canonical identity、hash、検証結果


> ［公開用複製で省略：内部の稼働場所］
