# Independent re-B-check (AC04–AC09 / R1) — Standing Core 4B

> 保存記録 2026-10-08。公開用複製の編集日 2026-12-23。原文を保持し、省略箇所を本文に示しています。

Reviewer: claude-code（独立、read-only）。2026-10-08。［非公開の依頼経路省略］
初回B-check: REPAIR_REQUIRED［内部参照省略］。範囲はR1（AC04–AC09/TP03–TP10）と、修正が直接もたらす影響に限った。

## 確認したもの


> ［公開用複製で省略：内部の保存位置・原本指紋］


**reviewerが独立に機械照合した結果**（12件すべて）
- persistされたstateで実際にinvalidationが付いたpairの集合は、事前登録したAFFECTED集合と**完全に一致**した。各caseは10 pairを分類している（TP10-sharedではM1/M2のSC-OUTCOMEの2 pair、他は1 pair）。
- 保存されたReviewerのrelation（dispositionとreason）は、事前登録した理由と**全pairで完全に一致**した。
- noticeの説明には、事前登録したbefore→afterの事実がそのまま含まれている。evidenceRefsは2件で、digestは実ファイルと一致した。
- implementation witnessのcode hashは、TP03だけが変化し、他の11件は不変である（TP05/TP08aの「codeが不変」という要件を満たす）。
- TP07のbaselineには「D3 is absent」と明記されている。TP10-sharedでは、M1とM2の双方のbasisに共有D2が明記されている（初回で指摘した「共有なし」との矛盾は解消した）。

**再実行**: 新しい隔離コピーで`run.ps1`を実行（PS5.1、chcp 932）し、**12 cases、347 checks PASS**を得た。repoのevidenceは前後で不変であることを確認した。

## 判定: PASS（AC04–AC09）

| AC | TP | 判定 | 根拠 |
|---|---|---|---|
| AC04 | TP03, TP10 | PASS | implementationを`sum%256`から`sum`へ変える（witnessの出力が0→256）。M1/SC-OUTCOMEのbasis.implementationを引用した理由で失効させ、旧PASSは引き継がない。M1の他のRuleとM2は、理由付きで維持される。 |
| AC05 | TP04a, TP04b, TP10 | PASS | TP04aはD1@1のbig-endian（258）からD1@2のlittle-endian（513）への変更、TP04bはclockの条件をUTC+0からUTC-2に変える（日付が08→07）。それぞれ別に実行し、依存しているpairだけが失効する。 |
| AC06 | TP05, TP06, TP07, TP10 | PASS | TP05は責任をX→X'に変え、codeは不変。TP06はD1の同一性を保ったまま、関係を診断用から権威値へ変える。TP07はbaselineに無かったD3（丸め込みを行うもの）を追加する。それぞれが、basisの該当fieldを引用して失効する。 |
| AC07 | TP08a, TP08b, TP10 | PASS | TP08aは、codeとbasisが不変のまま、overflow境界でのfailure F1を観測する。TP08bは、関連領域ClockSvcの順序逆転（C2）から、M1の受付順序への明示的な関係がある。無関係な対照（M2）は維持される。 |
| AC08 | TP09a, TP09b, TP09c, TP10 | PASS | 仮想のSC-OUTCOME前提（V1→V2）、同じRule文での解釈の変更（I1→I2）、authority前提の変更（D-17のdelegation失効、A1→A2）で、それぞれ該当pair（TP09cはM1/SC-AUTHORITY）だけが失効する。本番のRule/authorityを定義しているcontrol-plane.ps1は不変である。 |
| AC09 | TP03–TP10 | PASS | 全caseで、事前登録したaffected/非affectedの集合とその理由がある。必要な失効と非過剰失効を別々にassertしている。共有dependencyのケースでは、basisに明記された共有関係に沿って2 pairだけを失効させ、残る8 pairは維持する。 |

**AC01–AC03、AC10–AC12**は、初回B-checkのPASSを維持する。本修正はProductと既存の証拠を変えていないので、その判断に影響しない。

**全体の判定**: AC01–AC12はすべてPASSであり、Standing Core 4BのB-checkは**PASS**とする。

## 意味の範囲について（PASSの前提）

各caseは、「限定された意味モデル」（stipulated facts）と、決定的に動くwitness scriptで構成されている。外部のdependency障害や本番のRule変更を実際に起こしたわけではない。また、materialityの判断はfixtureのReviewer入力として与えられており、自動推論ではない（Designの責任分担どおり）。

固定AC/TESTが求めているのは、隔離fixtureによるcontrolled proofである。具体的には、変更の種類ごとの具体的な差分、basisとの関係、理由の追跡可能性、事前に固定した集合との一致である。本修正はそれを満たしている。そのため、上記の限定は固定基準と矛盾しない。

## 前提として残る事項（すべて許容。blockerではない）

- N2：TP11のno-noticeケースは、watcherが存在しないことの確認にとどまる（Operator解釈の(1)に合致）。
- N3：packet locatorの範囲が広い（fail-closedである）。本番で使う前に、専用の版付きevidenceの運用を推奨する。

> ［公開用複製で省略：非公開の運用手順］

- UIのブラウザ実働試験はない。
- fixtureのreviewer/changerは役割名であり、人間による独立レビューの証明ではない。
- 修正の試行履歴（attempt1/2）は保存されており、期待集合は変更されていない（報告とmanifestで確認した）。

## 境界

本再B-checkはread-onlyである。Standing Core COMPLETION、Operator Completion、production deploy/restart/migration、Matrix feedback、@17の再開、K-MAD-Coreへのwriteは、いずれも許可しない。これらは後続の別判断である。

## Related milestone record

> 公開用に2026-12-23追記。当時の原文の後に参考資料を案内しています。

- [2026年10月8日 マイルストーン本文](PERSISTENT_GOVERNANCE_MILESTONE.md)
