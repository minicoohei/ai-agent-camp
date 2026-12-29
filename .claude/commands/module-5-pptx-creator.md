---
description: When the user says /module-5-pptx-creator（Module 5 の pptx-creator による PPTX 生成を支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-5-pptx-creator`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 5: pptx-creator

教材「モジュール5・PPTX生成」の支援です。pptx-creator スキル（`pptx_creator.py`）を使い、トピックからのアウトライン生成と PPTX の作成を手伝ってください。`GEMINI_API_KEY` が未設定なら `/setup-api-key` を案内します。

## 手順

1. 演習に合わせて、トピック、テンプレート（`simple` / `standard`）、スライド数、聴衆、言語（`ja` / `en`）をそろえます。
2. 先に `--dry-run` でアウトラインを見ましょう。このときトピックは Gemini API に送られます。

```bash
python skills/pptx-creator/scripts/pptx_creator.py --topic "<トピック>" --template simple --slides 8 --audience business --language ja --dry-run --save-outline output/slides/outline.yaml
```

3. アウトラインを見せて承認をもらえたら、PPTX を生成してください。

```bash
python skills/pptx-creator/scripts/pptx_creator.py --outline output/slides/outline.yaml --template simple -o output/slides/deck.pptx
```

4. 出力パスを伝えれば完了です。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 元の PPTX は残し、別名で出力しましょう。

## 参照

- コース: `/ja/course/module-5?slideId=creator-details` または `slideId=exercise-3`
- スキル: `.claude/skills/pptx-creator/` の SKILL.md
