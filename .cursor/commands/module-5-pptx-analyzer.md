---
description: When the user says /module-5-pptx-analyzer（Module 5 の pptx-analyzer による PPTX 構造解析を支援）
nonInteractiveMode: compliant
---
## まずこれ（最短）

チャットで **`/module-5-pptx-analyzer`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 5: pptx-analyzer

教材「モジュール5・PPTX解析」の支援です。pptx-analyzer スキル（`analyze_pptx.py`）を使い、PPTX のスライド、図形、プレースホルダー、テキスト構造の解析を手伝ってください。

## 手順

1. 対象の PPTX を決めます。教材のサンプルは `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx` です。テンプレートの `.claude/skills/pptx-creator/templates/standard/template.pptx` も使えます。
2. 出力先を指定して解析しましょう。

```bash
python skills/pptx-analyzer/scripts/analyze_pptx.py courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --output-dir output/slides/analysis
```

3. スライドの画像が要るときは `--with-images` を付けます（LibreOffice などが必要です）。意味解析は `--with-gemini` です。こちらはファイルの内容が Gemini API に送られるので、ユーザーの承認を先にもらってください。
4. 出力された `*_structure.json` と `*_structure.txt` の場所と要点を伝えます。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 元の PPTX は残し、別名で出力しましょう。

## 参照

- コース: `/ja/course/module-5?slideId=analyzer-details` または `slideId=exercise-1`
- スキル: `.claude/skills/pptx-analyzer/` の SKILL.md
