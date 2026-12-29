---
description: When the user says /module-4-google-auth（Module 4 Lesson 4-1 の Google 認証と Gmail / Calendar の動作確認を支援）
nonInteractiveMode: incompatible
---
## まずこれ（最短）

チャットで **`/module-4-google-auth`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Google 認証テスト（Lesson 4-1）

教材「モジュール4・認証テスト」の支援です。`gog`（gogcli）はエージェントが実行し、結果を伝えてください。利用者のターミナル入力は不要です。

## 手順

1. 認証状態は `gog auth list` で分かります。未認証なら、先に **`/module-4-gcp-quick`** を済ませましょう。

```bash
gog auth list
```

2. 受信トレイが取得できるかを試します。

```bash
gog gmail search "in:inbox newer_than:1d" --account <メールアドレス>
```

3. 続いて予定の取得です。

```bash
gog calendar list --account <メールアドレス> --days 1
```

4. 報告は、成功か失敗かと件数だけで十分です。失敗したときは `lesson-4-1-gcp-appendix` の OAuth 設定と見比べてください。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-1-auth`（例: `/ja/course/module-4?slideId=lesson-4-1-auth`）
