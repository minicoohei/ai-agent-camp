---
description: When the user says /module-4-calendar（Module 4 Lesson 4-2 の Calendar を gog calendar で支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-4-calendar`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Calendar（Lesson 4-2）

教材「モジュール4・スケジュール調整」の支援です。`gog`（gogcli）の `gog calendar` を使い、予定の取得、空き時間の整理、予定の作成を手伝ってください。扱う範囲は Calendar です。

## 手順

0. まず `gog auth list` で認証済みのアカウントを見ます。対象のメールアドレスは AskUserQuestion で確認してください。そのアカウントの primary カレンダーだけを扱います。
1. 今日から7日分の予定を取得します。

```bash
gog calendar list --account <メールアドレス> --days 7
```

2. 取得した予定をもとに、空き時間を整理しましょう。空き時間の問い合わせコマンドを使うときは、`gog calendar freebusy --help` でオプションを調べてからです。
3. 予定を作る前に、タイトル、開始、終了、場所を見せてください。承認が得られたら実行に進みます。

```bash
gog calendar create primary --account <メールアドレス> \
  --summary "<タイトル>" \
  --from "YYYY-MM-DDTHH:MM:SS+09:00" \
  --to "YYYY-MM-DDTHH:MM:SS+09:00"
```

4. 「来週の空きに 1on1」のような言葉の指示も、同じ流れで扱えます。最後に結果を短くまとめてください。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-2`（例: `/ja/course/module-4?slideId=lesson-4-2`）
