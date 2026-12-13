# NuxtJPの公開Markdownとsem-langの接続境界

2026年10月28日更新。NuxtJPは人向けHTMLとエージェント向けMarkdownを生成し、
sem-langは明示的に選択された文書と語彙の意味を解決する。共通の文書配信の設計正本は
`nuxtjp/site-builder`の`docs/agent-readable-documents.ja.md`に置く。
NuxtJPの0.4.0 source candidateは公式MDC parser・rendererとVueを使ってHTMLと静的Markdownを
生成する。sem-langへは展開後の標準Markdownを渡す。正式公開・配備と意味連携の
受入は別である。この文書はsem-lang側の接続条件を定める。新しいparserの実装記録ではない。

## 既存実装を使う

- [sem-lang-vocabのDocument](../crates/sem-lang-vocab/src/document.rs)は、原文、行位置、
  見出し、プロパティ、リスト、引用、コード、表、段落の構造を保持する。
  `render()`は原文を返す。構造を認識しただけでは見出しの意味は確定しない。
- [toolingの文書接続](../crates/sem-lang-tooling/src/document_analysis.rs)は、その構造から
  意味解析用の行を取り出し、同じ物理行のプロパティと値の位置を維持する。
- [標準文書語彙](../crates/sem-lang-standard/definitions/document.sem)はDocumentPurpose、
  DocumentTarget、CompletionCriteria、EvidenceReference、OrderedStepsを定義する。
- [source_to_structural](../crates/sem-lang-frontend/src/current/source_structure.rs)は
  選択されたJSON構造に明示したCompileContextとbudgetを付ける。
  現在は配列とi64に収まらない数値を拒否する。

汎用CommonMarkとHTMLの構造解析はZixcelのdocument-processingが担当する。
`.sem`文書の構造と意味資源の選択は本ownerが担当する。NuxtのMDCや任意のVue部品、
frontmatter、JavaScriptをsem-langがそのまま受け入れる契約は作らない。

## 文書と意味の対応

一般のMarkdownは、一般の文書として公開できる。意味を検証する範囲だけを
選択された`.sem`文書または明示した対応付けとして扱う。見出しの表示名やJSON keyを
意味IDと同一視せず、実際のTermId、語彙版、compiled language、locale、contextを選択する。
日本語と英語の表示が同じ意味を指す場合も、選択した語彙に基づいて確認する。

文書の参照は対象を識別するために使い、その参照先を自動取得・実行しない。
ライセンス、出典、原文revision、出力digest、必要な根拠の取得時点を維持する。
文書ID、表示slug、意味ID、言語資源の版、公開packageの版は別の識別子として扱う。
原文からMarkdownや表示部品を展開した場合は、出力範囲と元の範囲の対応を別に残す。

UnknownやAmbiguous、未対応の表現、必要なcontextの欠落は診断として保持する。
表示用の説明文を「意味解決済み」に置き換えたり、JSONの配列順から手順の意味を推定したりしない。
対応付けた手順が妥当でも、外部操作を実行する権限は生じない。

## 公開と実行を分ける

意味解析前にownerが公開対象を選ぶ。非公開の原文、context、操作権限を公開Markdownや
Nuxt Contentの生成DBへ含めない。公開情報に付けるdigestは同一性の確認であり、
発行者の信頼、導入、実行の許可ではない。

本workspaceのcrateはsource-ownedで`publish = false`である。初期接続は固定sourceを
使うオフライン検証で受け入れる。Nuxtのブラウザー側でRust/Wasmや実推論サービスを
必須にせず、Markdown配信だけで意味解決やモデル推論を実行しない。

## 接続の受入条件

1. NuxtJP側の日英各1ページの固定入力から、HTMLとMarkdownで目的、対象、手順、
   制約、根拠が欠けずに出力される。MDCの参照記法だけを意味入力にしない。
2. 明示した語彙とcontextで意味を対応付け、日英の同じ意味IDと、異なる意味を区別する。
   見出し名が同じでも、別の対象や意味を勝手に統合しない。
3. 原文・出力の範囲、順序、参照、版を確認し、曖昧さや未定義の値を成功扱いしない。
4. 配列、小数、大きな数、上限超過、未対応node、未公開情報の混入は現在の境界で拒否する。
   将来の対応はownerの仕様・実装・試験で追加し、Nuxt側だけで独自に解釈を補わない。
5. [既存のsource-owner接続](../fixtures/source-owner-composition/README.md)と同様に、
   実ownerのインターフェースを使う。fixtureの成功を意味解決、実推論、公開配布、実配備の
   完了へ読み替えない。

関連する既存の文書検証は`node scripts/document-links.mts`。
言語機能を変更するときはREADMEにある検証手順と、この接続のconsumer試験を実施する。
文書上の責務整理だけを理由にRust全体のbuildや実モデルの取得を起動しない。
