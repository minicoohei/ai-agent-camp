---
description: "Lesson command"
chapter: "courses/aiagent/lesson03-core/module08-data-analysis"
duration: "約20分"
prerequisites: ["start-0-3"]
level: "beginner"
tags: ["data", "marimo", "excel", "spreadsheet"]
nonInteractiveMode: deferred
---
# 🎓 Lesson 8-1: Excel / スプレッドシートから Marimo へ取り込み

## 📍 このセッションでやること

**Lesson 8-1: Excel / スプレッドシートから Marimo へ取り込み** へようこそ！

| 項目 | 内容 |
|------|------|
| ゴール | 表計算のデータを Marimo ノートブックに読み込み、中身を確かめる |
| 所要時間 | 約20分 |
| 使うツール | pandas, openpyxl, marimo |
| 前提条件 | Python の仮想環境が使えること（Google Cloud は不要） |
| 教材ページ | [Module 8: データ分析](https://ai-agent.camp/ja/course/module-8) を並行参照 |

**このセッションの流れ:**
1. 環境を準備する
2. 架空の顧客データを作る
3. pandas で読み込んで中身を確かめる
4. Marimo ノートブックに取り込む

セッション終了時には、手元の表計算データを Marimo で扱える状態になります。

> **⚠️ データの扱い**: このレッスンは架空のデータを使います。実在の人を特定できるデータは入れないでください。

> **💡 ヒント**: AIの応答が途中で止まった場合は「続きを表示して」と入力すると再開します。

---

## 🎯 準備チェック

まずは準備が整っているか確認しましょう。

**AskQuestionの設定:**
```json
{
  "title": "🎯 セッション開始前の確認",
  "questions": [{
    "id": "readiness",
    "prompt": "準備はできていますか？",
    "options": [
      {"id": "ready", "label": "準備OK！始めましょう"},
      {"id": "check_prereq", "label": "前提条件を確認したい"},
      {"id": "different_lesson", "label": "別のレッスンに移動したい"}
    ]
  }]
}
```

(ready → Step 1へ)
(check_prereq → `python --version` を実行して結果を案内)
(different_lesson → モジュール一覧を表示)

---

## 🚀 Step 1: 環境を準備する

AskQuestion で「このまま進める / 例だけ確認 / スキップ」を選べます。

**AskQuestionの設定:**
```json
{
  "title": "🚀 Step 1: 環境を準備する",
  "questions": [{
    "id": "step_action",
    "prompt": "このステップをどうしますか？",
    "options": [
      {"id": "practice", "label": "このまま進める"},
      {"id": "review", "label": "例だけ確認する"},
      {"id": "skip", "label": "スキップする"}
    ]
  }]
}
```

**選択後の案内（例）**:

仮想環境を有効にして、次のコマンドを実行します。

```bash
python -m pip install marimo pandas openpyxl
marimo --version
python -c "import pandas, openpyxl; print(pandas.__version__, openpyxl.__version__)"
mkdir -p output/module8
```

**期待される結果**: 3つのライブラリがインストールされ、バージョンが表示されます。

---

## 🚀 Step 2: 架空の顧客データを作る

AskQuestion で「このまま進める / 例だけ確認 / スキップ」を選べます。

**AskQuestionの設定:**
```json
{
  "title": "🚀 Step 2: 架空の顧客データを作る",
  "questions": [{
    "id": "step_action",
    "prompt": "このステップをどうしますか？",
    "options": [
      {"id": "practice", "label": "このまま進める"},
      {"id": "review", "label": "例だけ確認する"},
      {"id": "skip", "label": "スキップする"}
    ]
  }]
}
```

**選択後の案内（例）**:

次の内容で `output/module8/customers.csv` を作ります。欠損と重複をわざと1件ずつ入れています。

```csv
customer_id,region,signup_date,orders,total_amount
C001,東京,2026-01-15,3,12800
C002,大阪,2026-01-22,1,4500
C003,東京,2026-02-03,5,31200
C004,福岡,2026-02-18,2,
C005,大阪,2026-03-05,4,22400
C006,福岡,2026-03-21,1,3900
C007,東京,2026-04-02,6,45600
C008,大阪,2026-04-19,2,9800
C008,大阪,2026-04-19,2,9800
```

続けて Excel 形式にも変換します。

```bash
python -c "import pandas as pd; pd.read_csv('output/module8/customers.csv').to_excel('output/module8/customers.xlsx', sheet_name='customers', index=False)"
```

> **📝 スプレッドシートの場合**: Google スプレッドシートは「ファイル > ダウンロード」から `.xlsx` または `.csv` で保存すると、同じ手順で読み込めます。自分のファイルを使う場合は、架空データか公開データにしてください。

**期待される結果**: `output/module8/` に `customers.csv` と `customers.xlsx` ができます。

---

## 🚀 Step 3: pandas で読み込んで中身を確かめる

AskQuestion で「このまま進める / 例だけ確認 / スキップ」を選べます。

**AskQuestionの設定:**
```json
{
  "title": "🚀 Step 3: pandas で読み込んで中身を確かめる",
  "questions": [{
    "id": "step_action",
    "prompt": "このステップをどうしますか？",
    "options": [
      {"id": "practice", "label": "このまま進める"},
      {"id": "review", "label": "例だけ確認する"},
      {"id": "skip", "label": "スキップする"}
    ]
  }]
}
```

**選択後の案内（例）**:

次のプロンプトを入力します。

```text
output/module8/customers.xlsx を pandas で読み込んでください。
次を順に表示してください。
1. 先頭5行
2. info()（列の型と欠損）
3. describe()
4. customer_id の重複件数
```

**期待される結果**: 9行のデータが読み込まれ、`total_amount` の欠損と `customer_id` の重複が1件ずつ見つかるはずです。

---

## 🚀 Step 4: Marimo ノートブックに取り込む

AskQuestion で「このまま進める / 例だけ確認 / スキップ」を選べます。

**AskQuestionの設定:**
```json
{
  "title": "🚀 Step 4: Marimo ノートブックに取り込む",
  "questions": [{
    "id": "step_action",
    "prompt": "このステップをどうしますか？",
    "options": [
      {"id": "practice", "label": "このまま進める"},
      {"id": "review", "label": "例だけ確認する"},
      {"id": "skip", "label": "スキップする"}
    ]
  }]
}
```

**選択後の案内（例）**:

`output/module8/import_notebook.py` の中身は次のとおりです。

```python
import marimo

app = marimo.App()


@app.cell
def _():
    import marimo as mo
    import pandas as pd
    return mo, pd


@app.cell
def _(mo, pd):
    raw = pd.read_excel(mo.notebook_dir() / "customers.xlsx", sheet_name="customers")
    raw
    return (raw,)


@app.cell
def _(mo, raw):
    mo.md(f"行数: {len(raw)} / 重複ID: {raw['customer_id'].duplicated().sum()} / 金額の欠損: {raw['total_amount'].isna().sum()}")
    return


@app.cell
def _(raw):
    cleaned = raw.drop_duplicates(subset="customer_id")
    cleaned
    return (cleaned,)


@app.cell
def _(cleaned):
    by_region = cleaned.groupby("region", as_index=False)["total_amount"].sum()
    by_region
    return


if __name__ == "__main__":
    app.run()
```

作ったらブラウザで開きます。

```bash
marimo edit output/module8/import_notebook.py
```

```text
出力先: output/module8/import_notebook.py
```

**期待される結果**: 読み込んだ表、重複を除いた表、地域ごとの合計が表示されます。

---

## ⚠️ よくあるトラブルと解決方法

### トラブル1: ModuleNotFoundError が出る
**原因**: 仮想環境の外で実行している
**解決プロンプト**:
```text
仮想環境を有効にしてから、python -m pip install marimo pandas openpyxl を実行してください。
```

### トラブル2: ファイルが見つからない
**原因**: ノートブックとデータの置き場所が違う
**解決プロンプト**:
```text
output/module8/ の中身を一覧にして、import_notebook.py と customers.xlsx が同じフォルダにあるか確認してください。
```

### トラブル3: 変数の再定義エラーが出る
**原因**: Marimo は1つの変数を1つのセルで定義する
**解決プロンプト**:
```text
エラーに出ている変数名を確認して、片方のセルの変数名を変えてください。
```

---

## ✅ チェックポイント
- [ ] ライブラリをインストールできた
- [ ] CSV と Excel の2つのファイルを作れた
- [ ] 欠損と重複を見つけられた
- [ ] Marimo ノートブックを開いて表を表示できた

---

## ➡️ 次のステップ

次の Lesson 8-2 では BigQuery に接続します。8-2 では Google Cloud のプロジェクトを使います。

**AskQuestionの設定:**
```json
{
  "title": "次のステップを選択",
  "questions": [{
    "id": "next_step",
    "prompt": "次に進む操作を選んでください",
    "options": [
      {"id": "next_auto", "label": "次のセクションを開始（/next_lesson）"},
      {"id": "next_window", "label": "新しいウィンドウで開始（/start-8-2）"},
      {"id": "finish", "label": "ここで終了する"}
    ]
  }]
}
```

**選択後の案内（例）**:
- next_auto → /next_lesson
- next_window → 新しいウィンドウで /start-8-2
- finish → 終了
