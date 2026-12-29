---
description: When the user says /module-4-gcp-appendix（Module 4 の GCP コンソール手順をチェックリストで支援）
nonInteractiveMode: incompatible
---
## まずこれ（最短）

チャットで **`/module-4-gcp-appendix`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: GCP 自分運用（Appendix）

教材「モジュール4・GCP を自分で運用したい方へ（`slideId=lesson-4-1-gcp-appendix`）」の支援です。Google Cloud Console はユーザーがブラウザで操作します。各ステップのチェックリスト、つまずきへの対処、用語の短い説明を届けてください。

## 手順

1. **プロジェクトと API**: プロジェクトはできていますか。Gmail、Calendar、Drive、Sheets、Google Docs の API が有効かも一緒に見ます。
2. **課金**: 請求先アカウントがプロジェクトにリンクされていれば完了です。
3. **OAuth クライアント**: 「認証情報を作成」から OAuth クライアント ID を選びます。種類は**外部**・**デスクトップアプリ**です。JSON のダウンロードまで確かめてください。
4. **OAuth 同意画面**: Branding の必須項目を埋めましょう。**テストユーザー**には自分の Google アカウントを追加します。

**つまずいたとき**

- ウィザードが同意画面の入力を先に求めることがあります。その場合は手順4の Branding を済ませ、手順3に戻ってください。
- ダウンロードした JSON は Git の管理外に置きます。参照には `.env` や Credential Manager を使いましょう。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。

## 参照

- コース: `slideId=lesson-4-1-gcp-appendix`（例: `/ja/course/module-4?slideId=lesson-4-1-gcp-appendix`）
