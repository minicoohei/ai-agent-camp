---
description: When the user says /module-5-pptx-converter（Module 5 の pptx-converter によるテンプレート変換を支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-5-pptx-converter`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 5: pptx-converter

教材「モジュール5・PPTX変換」の支援です。pptx-converter スキル（`pptx_converter.py`）を使い、テーマ、アニメーション、SmartArt を保った内容の差し替えや、要素一覧の書き出しを手伝ってください。`GEMINI_API_KEY` が未設定なら `/setup-api-key` を案内します。

## 手順

1. 元の PPTX と新しいトピックを聞きます。教材のサンプルは `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx` です。
2. 基本は `convert` の一括変換です。ファイルの内容が Gemini API に送られるため、承認をもらってから実行してください。

```bash
python skills/pptx-converter/scripts/pptx_converter.py convert courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --topic "<新しいトピック>" -o output/slides/converted.pptx
```

3. 差し替えの対象になる要素は `extract` で YAML に出して確かめられます。`--no-gemini` を付ければ手元で完結します。

```bash
python skills/pptx-converter/scripts/pptx_converter.py extract courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx -o output/slides/mapping.yaml --no-gemini
```

4. 最後に出力パスを伝えれば完了です。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 元の PPTX は残し、別名で出力しましょう。

## 参照

- コース: `/ja/course/module-5?slideId=converter-details` または `slideId=exercise-2`
- スキル: `.claude/skills/pptx-converter/` の SKILL.md
