# Pictiaの開発原則・実装規約・レビュー基準を分離する

- マージ日: 2026-12-21 11:29:58 JST
- 対象PR: [#52 docs: Pictiaの開発スキルとコード規約を追加](https://github.com/ooooose/pictia/pull/52)
- マージコミット: [6becc2e](https://github.com/ooooose/pictia/commit/6becc2ebfe8fa2b646fa8f8e75f9ca9cf25c20c9)
- 関連Issue: PR本文・PR会話・Issue検索から別Issueへのリンクは確認できず。#52自体のPR Issueを確認。
- 変更ファイル:
  - `.agents/skills/pictia-principles/SKILL.md`
  - `.agents/skills/pictia-implementation/SKILL.md`
  - `.agents/skills/pictia-review/SKILL.md`

## 開発の経緯

Pictiaの実装・リファクタリング・レビューで共通して参照できる開発ルールを整備した。最初は単一の開発スキルに方針を集約していたが、内容が増えてきたため、最終的に役割ごとに3つのスキルへ分割した。

1. **pictia-principles**: プロダクトの価値観、技術選定、アーキテクチャ、ディレクトリ構成など、判断の上位原則。
2. **pictia-implementation**: React / Next.js、TypeScript、UI、データアクセス、セキュリティ、非同期処理など、実装時の具体的な規約。
3. **pictia-review**: 正しさ、保守性、セキュリティ、性能、アクセシビリティ、テストを確認するレビュー観点と出力形式。

この分割により、「何を優先するか」「どう実装するか」「どう品質を確認するか」を分けて参照できる。PR本文には旧来の単一ファイル名も記載されているが、最終差分で確認できるのは上記3ファイル。

## 技術的な学び

### 1. プロダクト原則を実装ルールより上位に置く

PictiaはSNS機能の拡張よりも、クリエイターが作品と作家性を伝える展示体験を重視する。そのため、判断の優先順位を次のように明文化した。

- 直感的でストレスのないユーザー体験
- 初期表示・操作・画面遷移のパフォーマンス
- 不要なコード・通信・依存を持たない軽量性
- アクセシビリティとレスポンシブ対応
- セキュリティとデータ整合性
- 読みやすく変更しやすい保守性

軽量化を理由に安全性やUXを犠牲にしないこと、将来の可能性だけで先回りした複雑さを導入しないことも重要。

### 2. Next.jsではServer Componentsを基本にする

- Server Componentsをデフォルトにし、状態・イベント・ブラウザAPIが必要な最小範囲だけClient Componentにする。
- `'use client'` はコンポーネントツリーのできるだけ末端に置く。
- サーバー側で取得できるデータは原則サーバー側で取得する。
- Client Componentへ渡すデータは必要最小限にする。
- Drizzle、DBドライバー、秘密情報、サーバー専用ユーティリティをサーバー側に閉じ込め、必要に応じて `server-only` を使う。

これにより、サーバー専用依存がブラウザ向けJavaScriptへ混入するリスクを抑えられる。依存追加時はサイズ・依存数・保守状況・ライセンス・セキュリティ・代替案を確認し、必要に応じてバンドルを実測する。

### 3. DBアクセスとSupabaseの責務を分ける

技術方針は次のとおり。

- 通常のDBクエリ: Drizzle ORM
- 認証・セッション: Supabase Auth（`@supabase/ssr`）
- 画像等のファイル操作: Supabase Storage公式クライアント
- 入力・外部データの実行時検証: Zod
- DBアクセスと接続情報: サーバー側に限定

DrizzleとSupabaseを併用するときは、DBへの直接接続がSupabase AuthのユーザーJWTを自動的に引き継ぐわけではない点に注意する。RLSを利用する場合、検証済みユーザーのJWT claimsと適切なDB roleを同一トランザクション内で設定し、transaction-localな設定でコネクションプール間の状態漏れを防ぐ。

通常のユーザー操作でRLSを迂回する権限やService Roleを使わないことも明文化した。

### 4. SQLインジェクション対策はクエリの書き方で守る

- ユーザー入力をSQL文字列へ直接連結しない。
- パラメータ化されたDrizzleクエリを使う。
- 動的なテーブル名・列名・ソート条件はallowlistで制限する。
- TypeScriptの型だけを信頼せず、API・フォーム・URLパラメータなどの外部入力をサーバー側でZod等により検証する。

ORMを採用しても、生SQLや動的SQLの誤った組み立てによるリスクが自動的になくなるわけではない。

### 5. RLSは認証とは別にテストする

認証（誰であるか）と認可（何を許可するか）は別の責務。画面で操作を隠すだけでは認可にならない。

DB / RLSの変更時は、少なくとも次の立場を分けて検証する。

- 所有者
- 別ユーザー
- 未認証ユーザー
- 公開閲覧者

SELECT / INSERT / UPDATE / DELETEごとのポリシー、公開データと所有者データの範囲を確認する。

### 6. UI/UXと品質確認を実装完了条件に含める

loading / empty / error / success、未公開、権限不足などを区別し、ユーザーに次の行動を示す。レスポンシブ、キーボード操作、フォーカス表示、セマンティックHTML、フォームのlabelとエラー関連付け、コントラスト、prefers-reduced-motionも確認対象とする。

レビューでは、重大度の高い指摘から具体的な箇所・影響・再現条件・修正案を提示し、実際に確認した内容と未確認事項を分ける。lint・型チェック・テスト・buildを実行していない場合、成功したように扱わない。

## PRの確認記録

- PRはドキュメントのみの変更で、最終差分は3ファイル・330行追加。
- PRメタデータ上のコミット数は7。確認できたコミットメッセージは、単一スキルの追加・拡張から3スキルへの分割までの流れを示している。
- PR会話コメント、レビュー提出、インラインレビューコメントはいずれも0件。
- PRのラベルはなし。
- PR本文に別Issueへの参照はなく、関連Issueも特定できなかった。
- 添付画像・資料はPR本文・会話・Issue情報では確認できなかった。
- ドキュメント変更のため、lint / 型チェック / テスト / buildは対象外とPR本文に記載されている。実行結果は未確認。

## 参照

- [Pictia PR #52](https://github.com/ooooose/pictia/pull/52)
- [pictia-principles/SKILL.md](https://github.com/ooooose/pictia/blob/main/.agents/skills/pictia-principles/SKILL.md)
- [pictia-implementation/SKILL.md](https://github.com/ooooose/pictia/blob/main/.agents/skills/pictia-implementation/SKILL.md)
- [pictia-review/SKILL.md](https://github.com/ooooose/pictia/blob/main/.agents/skills/pictia-review/SKILL.md)
- [GitHub REST API: Pull requests](https://docs.github.com/en/rest/pulls/pulls)
