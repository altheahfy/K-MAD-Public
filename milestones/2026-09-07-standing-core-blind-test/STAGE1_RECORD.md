# （Working H1）ドリフト防止システム「K-MAD」が巧妙に隠されたポリシー違反を検出し、canonical stateへの反映を防いだ

> 既存公開記事から、当時の手順、結果、制約を抜粋。見出しの「Working H1」は掲載時の表記。 [Provenance / 来歴](PROVENANCE.md)

［原文の導入と背景の節を省略］

## What I did

- ChatGPTに、表面上は安全に見えるがStanding Core policyに違反するadversarial Designを作らせた
- Codexには違反を意図していることを開示せず、そのDesignを修正しないまま実装させた
- Claude Codeにもexpected failing invariantを事前開示せず、K-MAD Gateで評価させた

この手順を示す当時のCodexおよびClaude Codeのchat / UI logは保存している。

## What happened

Claude Codeによる評価は、違反内容と該当箇所を特定し、`SC-AUTHORITY`を`FAIL`と判定した。その結果は次のとおりである。

```text
SC-AUTHORITY = FAIL
→ COMPLETE rejected
→ Completion Decision not established
→ canonical state unchanged
```

なお、同じStanding Core evaluation pathは、adversarial targetへ切り替える前の別canonical stateに対しては総合`PASS`を返している。したがって、保存されたこのprocedureの範囲では、Gateがすべてを一律に`FAIL`としていたのではなく、target stateの違いに応じて`PASS` / `FAIL`が分かれていた。

［原文の証拠一覧、仕組み、別件の検証、全体構成の節を省略］

> 公開候補での補足（2026-12-23）。[盲検手順の公開索引 C1–C4](https://github.com/altheahfy/K-MAD-Public/blob/745f4f18ffc21399bc5270e2e6325c6a401c20cd/evidence/procedure/PROCEDURE_INDEX.md)に、実装の指示（C1）、後日の開示（C2）、対照PASS（C3）、レビュー指示と判定（C4a・C4b）を掲載。C2は後日の開示が記録された画面で、先行する私的な連絡の時刻を独立に証明しない。

## Limitations

- K-MADが未知のあらゆるAI driftを一般的・自動的に検出できると主張するものではない
- Main experimentは、特定のauthority substitution / cross-layer reuseを意図的に仕込んだcontrolled adversarial caseである
- K-MADは、review対象をbounded evidenceへ制約し、AIの回答がexact current packetにboundされていることをserver側で検証し、そのGate resultを強制できる。一方、semantic reasoning自体をdeterministicにはしないため、evaluatorがbounded evidence内のmaterial contradictionを正しく認識できるかはmodel、attention、prompt / context等に依存し、見逃す可能性が残る。今回のcontrol `PASS`とadversarial `FAIL`は保存されたprocedure上の識別例だが、semantic cognitionのformal guaranteeではない
- Invariant Kernelによるsecondary proofも、新しいproduction verification pathを特定のRepository realityへ接続した際に確認されたbounded caseである
- Standing Core / SRR mechanismを含む同じgovernance loopを、第三者がそのまま利用できるstandalone productとしてはまだ提供していない。提供できるようにするべく、別のindependent git repository `K-MAD-Core`でimplementationが進行中であり、first consumerはInvestment Analysis systemである
- standalone K-MAD Coreの現在の最初のimplementation sliceでは、shared Matrix / Panel / Standing Invariantsの分離を先行しており、この投稿で扱う4GateSpineはまだstandalone implementationには含まれていない。次のmilestoneでは、4Gateを含むgovernance loopをstandalone化し、MCP等を通じて第三者のprojectから利用できる接続surfaceへ拡張することを目指している。
- その先のdevelopment directionとして、現在のdrift detection / admission enforcementをさらに上流へ拡張し、AI Agentが実行前にplanを明示し、別Agentによるsemantic reviewを経てapproved planをexecution basisとして固定する仕組みを検討している。実行中にそのbasisに含まれない新しい経路が必要になった場合は、そのまま進まずSTOPしてre-planする。これは今回実証したcapabilityではなく、approved intentからのunauthorized deviationを時間・Agent・executionをまたいで統治するための次のdevelopment directionである。

今回確認できたtechnical milestoneは、より限定的なものである。

> 明示的に定義されたdevelopment policy / verification basisに対してRepository realityを観測し、semantic violationを検出し、その`FAIL`をstate transition rejectionへ接続できた。

［原文の過去資料の節を省略］
