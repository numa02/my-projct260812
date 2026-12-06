# 週間時間割・生徒メモ・所見作成支援ツール

学校の教員向けのWebアプリです。授業ごとに生徒別のメモを残しておき、学期末にはそのメモをもとにAIが所見文（通知表の文章）の下書きを作ります。教員は下書きを確認・修正してから保存します。

元小学校教員として、学期末に記憶を頼りに所見を書く負担を減らしたいと考えて個人で開発しました。

- アプリ：https://my-projct260812-two.vercel.app （利用にはアカウント登録が必要）
- 使い方説明書（ログイン不要）：https://my-projct260812-two.vercel.app/manual

## 主な機能

- クラス・生徒名簿の管理（CSV／テキスト貼り付けでの一括登録）
- 時間割マスタの設定と、週ごとの時間割の表示・個別変更
- 授業ごとの生徒別メモ、授業以外の場面の「生活記録」
- 単元の登録と、単元ごとのメモ整理
- AIによる所見文の下書き生成（学習・生活・総合の3種類、期間と文字数を指定）
  - OpenAI／Anthropic／Geminiから選べます。APIキーがない場合は、プロンプトをコピーして外部のAIチャットに貼り付けて使えます
- プロンプトのひな形の編集、全データのエクスポート

## 技術スタック

| 分類           | 使用技術                                                                |
| -------------- | ----------------------------------------------------------------------- |
| フロントエンド | Next.js（App Router）、TypeScript、TanStack Query、react-hook-form、zod |
| バックエンド   | Hono（Next.jsのRoute Handlerにマウント）                                |
| DB・認証       | Supabase（PostgreSQL、Supabase Auth、RLS）                              |
| ホスティング   | Vercel                                                                  |
| テスト         | Vitest、React Testing Library、Playwright                               |

## 設計で工夫した点

- **APIを最小限にする**：秘密情報（AIプロバイダのAPIキー）を扱う処理だけをHono経由にし、それ以外のCRUDはブラウザからSupabaseへ直接アクセスします。他の教員のデータを見られないようにする防御は、RLS（行レベルセキュリティ）に一本化しています。
- **APIキーの暗号化**：APIキーはAES-256-GCMで暗号化して保存します。暗号化鍵はDBに置かず、教員IDを付加情報（AAD）に含めることで、暗号文が別の行に写されても復号できないようにしています。
- **生徒の実名をAIに送らない**：AIに送るプロンプトでは、生徒名を仮名コードに置き換えます。メモごとに「AIに送らない」指定もできます。
- **ルールの最終判断はDB側**：入力チェックはzodスキーマをフロントとDB呼び出しの両方で使い回しつつ、最終的な検証はDBの制約とPostgres関数で行っています。

## テスト

- 単体・結合テスト：Vitest（下のDBテストを含めてテストファイル約50件）
- DBテスト：ローカルのSupabaseに対して、RLSとPostgres関数の動作を検証（10ファイル）
- E2Eテスト：Playwright（主要画面ごとに18ファイル）
- 機能ごとの手動テストケース：[docs/features/](./docs/features/README.md)

## 開発の進め方（Claude Codeの活用）

Claude Codeを使って開発しています。AIの出力はそのまま取り込まず、ドキュメントとテストで確認してから反映しています。

- 開発ルールを [CLAUDE.md](./CLAUDE.md) にまとめ、アーキテクチャ方針や「やってはいけないこと」をAIと共有しています。
- 機能を追加するときは、要件 → 影響範囲 → 設計 → テストケースの順に `docs/features/<機能名>/` へ文書を作ってから実装します（手順は [.claude/skills/feature-change](./.claude/skills/feature-change/SKILL.md)）。
- 変更はブランチを切り、Pull Requestで取り込んでいます。

## ドキュメント

| ファイル                                       | 内容                                     |
| ---------------------------------------------- | ---------------------------------------- |
| [docs/requirements.md](./docs/requirements.md) | 要件定義（ユーザーストーリー、機能要件） |
| [docs/design.md](./docs/design.md)             | 技術設計（構成、API、セキュリティ）      |
| [docs/data-model.md](./docs/data-model.md)     | データモデル                             |
| [docs/design/](./docs/design/)                 | デザインシステム、画面設計、画面遷移     |
| [docs/tasks.md](./docs/tasks.md)               | タスク表                                 |
| [docs/bugs.md](./docs/bugs.md)                 | 不具合の記録（原因と修正）               |

## ローカルでの起動

```bash
npm install
supabase start      # ローカルのSupabaseを起動
npm run dev         # http://localhost:3000
```

テストは `npm run test`（Vitest）、`npm run test:db`（DBテスト）、`npm run test:e2e`（Playwright）で実行します。
