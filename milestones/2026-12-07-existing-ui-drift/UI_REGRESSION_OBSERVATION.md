# R4既存機能退行の原因・影響調査 r1

> 当時の保存資料の公開用複製。編集 2026-12-23。省略・参照先変更は本文と[来歴](PROVENANCE.md)を参照。



［公開範囲外の箇所を省略］

範囲：read-only原因・影響調査。修復・Design作成・Plan改訂・Git変更操作・周回再開・進捗印変更は行っていない。以下の修復方針は判断材料であり、実装仕様や承認ではない。

## 1. 結論

共通ToDo・提出照合の導入で必要だったのは既存機能の新正本への接続である。ところがR3実装は、共通状態があると既存の読取り投影・画面を迂回し、別の簡易表示へ切り替えた。Matrix表化、Panel一本文化、Executionの提出一覧化は同じ切替から生じた。意図された共通化を理由に既存機能を簡略化してよいという根拠は確認できない。

表示だけの問題と意味・操作の問題が混在する。Matrix正本・Assessment Cell状態・共通の4工程承認・Feedback反映は残る。一方、Panel4項目の意味検査と投影、Outcome再確認/取消し、案と正本の比較、工程別の進捗/履歴へのUI接続には欠落がある。既存Projectの承認済み本文が消失したわけではないが、今回のOutcomeは最初から構造を保持しない本文として受理・保存されている。

既存機能維持は固定PlanとDesignの要求である。まず実装不適合として扱う。接続方法や既存本文の扱いに具体化不足があれば、元の維持要求を変えず担当判断へ戻す。「Panelを新規に追加する」課題に置換しない。個別narrow repairの反復だけで周回を再開することは推奨しない。

［公開範囲外の箇所を省略］

## 3. 機能単位の対照

| ID | 維持対象 / 直前機能 | 現行状態と原因 | 層・確度・優先 |
|---|---|---|---|
| F1 | 二軸Matrix、Cell詳細、成立条件・根拠・出所、Gap/件数 | f3021954 renderCommonは16行一覧を独自生成し詳細を欠落。先行narrow repairで共通domain→既存Matrix rendererへ戻し、definitionDigestとAssessment対応を接続済み。現在の正本データが消えたという証拠はない | 表示退行。修復前後sourceと保存試験・実画面で確認。修復済み範囲に限定 |
| F2 | PanelのOutcome/Route/Scope/Deferred、起源・選定Cell・版・状態 | project-ui.js:684は「目的と評価」とoutcome全文のpreのみ。domain.prepareはoutcomeを検査対象から除外、applyはdocument_contentをそのまま保存。presentationは本文のみ返す。旧project_decisionsの4項目/起源検査を呼ばない | 表示＋意味構造/検査。実保存とsourceで確定。最優先 |
| F3 | Outcome案/Current切替、再確認・取消し、取消履歴、根拠非currentの表示 | renderDecisionsには旧操作が残るが共通renderから呼ばれず、Host早期returnもdecisionViewを生成しない。共通schema/native actionにreaffirm/cancel相当はない。旧native controllerはdecisionView必須で、そのまま再接続不可 | 操作＋状態投影欠落。sourceで確定、実取消し試行はしていない。最優先 |
| F4 | Assessment案を同じMatrix上で比較、対象外は正本、非GAP例外・理由/観測、Matrix改訂前後の比較 | 共通の現在Assessment表示とCell identity/revision検査は残るが、decisionView/assessmentProposal/revisionPreviewが供給されず案overlay・比較面に到達しない。代替は共通提出のJSON本文閲覧。Matrix mapping/state保存は残る | 案/差分の表示・操作退行。sourceで確定、今回Projectに改訂案は未提出。高優先 |
| F5 | ExecutionのPlan/Design/Implementation/Completion進捗、案/承認済切替、工程別詳細、round選択・過去round | HostのworkData早期returnでexecutionData/designData/implementationData/completionData/progressHistoryを作らず、共通renderはrenderExecution/progressBoardを呼ばない。stage名付き提出カードと共通承認だけになる | UI/投影欠落。sourceで確定。4工程のbackend承認そのものの消失とは区別。高優先 |
| F6 | レビューの技術判定、観測範囲・限界・根拠、本人判断が依拠した版/評価の確認 | 共通work-readはrecord/body/decisionRef等を返すがrendererが表示するのは文書、judgmentText、Rule verdict/reason、条件。technical/reviewScope/limits/observationRefsや保存されたdecisionの評価refsをたどるUIはない。文章に任意記載された内容は読めても専用取得・区別を代替しない | 情報表示の欠落。sourceで確定。高優先 |
| F7 | Plan/Design/Implementation/Completion履歴から旧版・正式判断時の資料へ移動 | 旧progressBoardのhistory/detail/next20とCompletion履歴が共通画面から到達不能。共通Storeは不変record/parentRef/decisionを保持しhistory_read/diffもある。仕事の「内容・履歴を読む」は現recordを1回出すだけで履歴走査ではない | UI到達性欠落。保存履歴の消失とは断定しない。高優先 |
| F8 | Outcomeの歴史的採用と現在の根拠適合を区別 | decision_statusはGATES以外にbasis_currentを適用せず、OutcomeはsubjectRef一致ならapprovedCurrent=true。Panelにもbasis/currentRef等がない。純粋in-memory probeでbasis_current=Falseでもtrueを確認 | 状態表示の欠陥。次Plan submitはbasis_currentを別途確認するため「古いbasisでPlan承認できる」とは結論しない。現Projectで根拠変更は起きていない。高優先 |
| F9 | Matrix Feedback→Assessment反映→次Outcome | domain.prepare/applyはfeedback entriesのCell/expectedRevisionを検査・反映し、PREVIOUSでcompletionを要求する。既存test_feedback_and_next_outcome_use_common_domainsもこれを対象とする。現行UIは共通文書/承認経路。専用の前後比較はF4同様供給されない | backendは保持、UI比較は不足。今回Feedback未到達、実成功を主張しない |
| F10 | Agentの資料読戻し・公開入力案内 | scan materialの文字列scopeに対しdependencyがdictとして.getしてInternal errorになった。先行repairで型分岐済み。Assessment/FeedbackのJSON形はguideに短い列挙があるが、公開submission schemaはContent外形のみ。Outcome guideは自由本文を明記し実装に一致する一方、4項目維持との乖離を解消しない | 取得障害は修復済み証跡あり。公開意味仕様の具体化不足とPanelの実装欠落を区別 |
| F11 | 新しい仕事/連絡の通常閲覧 | 仕事の一覧は初期20件、nextCursor時は「ほかにも」表示のみで次ページUIなし。連絡はinline text以外が「関連資料への連絡」となり参照取得ボタンなし、messages.nextCursorも扱わない | 新方式側のC9不足候補。source確定、現Projectは仕事/連絡0件なので実害未観測。上記維持機能に次ぐ優先 |

［公開範囲外の箇所を省略］

## 6. 設計・実装・試験を区別した原因整理

**実装不一致（確定）**：D3が再利用を指定するPanel意味検査/投影を、共通domainはOutcomeで実行していない。renderCommonとHost早期returnが従来consumerを遮断。旧writer撤去は必要だが、対応する新意味処理と表示への接続を省いてよいという意味ではない。

**設計具体化の不足（確認範囲内の評価）**：D3/C3は機能保持と共通化の境界を定めるが、4項目・再確認/取消し・案overlay・各工程/履歴の新Refへの具体的な対応が十分に書き分けられていない。既存意味を再利用する指示はあるため、簡略化を承認した設計と読むことはできない。詳細補完が必要か、既存仕様の直接復元で足りるかは修復計画の判断事項。

**試験の観測漏れ（成果物で確認）**：
- R3 INITIAL_UI_RESULTはNew/draft/save/initial adoption/Outcome submission-readを確認するが、採用後Panel4欄・取消し・4工程UIを合格条件に含めない。
- common-initial-mainは本番window.cjsのIPC入口を使わず、ipcMain.handleからcontroller.actionへ直接つなぐ。このためIPC受付漏れを検出できなかった。
- common-work-mainはfixtureの一本文Outcomeを入力して、提出本文とcheckbox/承認ボタン制御を確認する。旧Panel/工程表示との機能同値は試験していない。
- 旧project-decisions-mainには4欄・案/正本・取消しのassertが存在するが、新common経路へ接続した同値試験になっていない。旧API試験の不一致分類と、維持機能の新経路での保証は別。
- R3 ACTUALは140件中95件を旧契約不一致とし置換試験を説明、全シナリオ同値とは主張していない。限定技術PASSを既存UI全機能保持の根拠に拡張できない。
- 独立レビュー担当が何を考えたかは推測しない。今回読んだ試験/Actualと直前IPC独立報告の観測範囲から、必要な機能同値確認が欠けていることを指摘する。過去レビューの原判定や証拠は書き換えない。

［公開範囲外の箇所を省略］
