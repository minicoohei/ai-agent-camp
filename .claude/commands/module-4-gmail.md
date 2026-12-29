---
description: When the user says /module-4-gmail（Module 4 Lesson 4-3 の Gmail を gog gmail で支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-4-gmail`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Gmail（Lesson 4-3）

教材「モジュール4・朝のブリーフィング」の支援です。`gog gmail` を使い、未返信の検出、優先度の整理、返信案の作成を手伝ってください。

## 手順

1. 対象のアカウントと日数を聞き、受信トレイを期間で絞って検索します。件数の上限の付け方は `gog gmail search --help` で調べられます。

```bash
gog gmail search "in:inbox newer_than:7d" --account <メールアドレス>
```

2. 候補のスレッドを開きましょう。最後の発言が相手のものは、未返信の候補です。

```bash
gog gmail thread get <スレッドID> --account <メールアドレス>
```

3. 優先度の順に並べ、返信案はチャットに出してください。Gmail の下書きに残す方法は `gog gmail drafts create --help` で分かります。保存は承認のあとです。
4. 送信には、ユーザーの承認が必要です。宛先、件名、本文を見せてください。送り方は `gog gmail send --help` で調べます。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-3`（例: `/ja/course/module-4?slideId=lesson-4-3`）
