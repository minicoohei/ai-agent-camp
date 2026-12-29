---
description: When the user says /module-4-gas（Module 4 Lesson 4-6 の GAS と clasp の連携を支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-4-gas`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: GAS / clasp（Lesson 4-6）

教材「モジュール4・定型業務の自動化」の支援です。`gas-clasp-ops` スキルと `clasp` を使い、プロジェクト作成、push、デプロイを手伝ってください。

## 手順

1. はじめに `clasp` が使えるかを確かめます。未ログインの場合はログインを案内してください。

```bash
npx -y @google/clasp --help
npx -y @google/clasp login
```

2. 新しいスタンドアロンプロジェクトの作成コマンドは `npx -y @google/clasp --help` で調べます。作る内容を見せ、承認をもらってから実行しましょう。
3. 既存プロジェクトは一覧から選びます。対象は dry-run で確かめられます。

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py --list
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <フォルダ> --dry-run
```

4. push の前に、対象と変更内容の承認が必要です。デプロイの承認は別にもらってください。

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <フォルダ>
python skills/gas-clasp-ops/scripts/clasp_ops.py deploy --project <フォルダ>
```

5. トリガーと定期実行は、教材の総合演習に沿って少しずつ足していきます。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-6`（例: `/ja/course/module-4?slideId=lesson-4-6`）
- スキル: `.claude/skills/gas-clasp-ops/` の SKILL.md
