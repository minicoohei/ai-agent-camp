---
description: When the user says /module-4-sheets（Module 4 Lesson 4-5 の Google Sheets を gog sheets で支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-4-sheets`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Sheets（Lesson 4-5）

教材「モジュール4・データ連携」の支援です。`gog sheets` を使い、範囲を指定した取得とプレビュー、CSV の書き出しを手伝ってください。

## 手順

1. まずスプレッドシート ID と範囲をそろえます。足りない情報はユーザーに聞いてください。
2. 範囲を指定して取得し、先頭の行を見せましょう。大きいデータは範囲を分けると扱いやすくなります。

```bash
gog sheets get <スプレッドシートID> "Sheet1!A1:D10" --account <メールアドレス>
```

3. CSV の保存は、保存先を見せて承認をもらってからです。

```bash
gog drive download <スプレッドシートID> --account <メールアドレス> --format csv --out ./downloads/sheet.csv
```

4. 書き込みのコマンドは `gog sheets --help` で調べられます。変更する範囲と値を見せ、承認のあとで実行してください。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-5`（例: `/ja/course/module-4?slideId=lesson-4-5`）
