---
description: When the user says /module-4-drive（Module 4 Lesson 4-4 の Google Drive を gog drive で支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-4-drive`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Drive（Lesson 4-4）

教材「モジュール4・ファイル管理」の支援です。`gog drive` を使い、一覧、アップロード、ダウンロード、形式を指定した書き出しを手伝ってください。

## 手順

1. 対象のアカウントを確かめてから、件数を絞ってファイル一覧を出します。

```bash
gog drive ls --account <メールアドレス> --max 10
gog drive ls --account <メールアドレス> --query "name contains '議事録'"
```

2. ダウンロードや書き出しの前に、保存先を見せてください。承認のあとで実行します。

```bash
gog drive download <ファイルID> --account <メールアドレス> --format xlsx --out ./downloads/sheet.xlsx
```

3. アップロードでは、送るファイルと置き先フォルダを見せて承認をもらいましょう。

```bash
gog drive upload <ローカルパス> --account <メールアドレス> --parent <フォルダID>
```

4. 共有や削除のコマンドは `gog drive --help` で調べられます。実行は承認のあとです。
5. 仕上げに、保存先のパス、権限、共有範囲を伝えてください。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-4`（例: `/ja/course/module-4?slideId=lesson-4-4`）
