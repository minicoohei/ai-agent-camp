---
description: When the user says /module-4-gcp-quick（Module 4 Lesson 4-1 で自分の OAuth JSON を使った gog 認証を支援）
nonInteractiveMode: incompatible
---
## まずこれ（最短）

チャットで **`/module-4-gcp-quick`** を実行すると、このレッスン用の指示が一括でコンテキストに載ります。

# Module 4: Google 認証（gog）（Lesson 4-1）

教材「Google 認証（gog）（`slideId=lesson-4-1-gcp`）」の支援です。`gog`（gogcli）はエージェントが実行し、結果を伝えてください。利用者がターミナルに入力する作業はありません。

前提を確認しましょう。作業ディレクトリは教材ワークスペースのルートです。OAuth クライアント JSON には、受講者が Google Cloud で作ったデスクトップアプリ用のものを使います（前のスライド `lesson-4-1-gcp-appendix`）。パスの例: `credentials/my-google-workspace-oauth.json`

## 手順

1. `gog` の有無と認証状態を順に調べ、結果をまとめてください。

```bash
gog --version
gog auth list
```

`gog` が無いときは `brew install gogcli` で入ります。Homebrew が無い環境では https://github.com/steipete/gogcli/releases から入手してください。同名の別リポジトリがあるので、URL はこのとおりに指定してください。

2. ダウンロードした OAuth クライアント JSON のパスをユーザーに聞きます。まだ無ければ `lesson-4-1-gcp-appendix` の手順で作れます。JSON の中身は画面に出さないでください。
3. 指定方法を `gog auth credentials set --help` で調べてから、JSON のパスを登録します。

```bash
gog auth credentials set --help
```

4. ログインに使う Google アカウントを聞いてから、次のコマンドでアカウントを追加しましょう。

```bash
gog auth add <メールアドレス>
```

ブラウザに未確認アプリの画面が出たら「詳細」を開き、自分のアプリ名へ進みます。基本の同意とスコープ（Calendar、Gmail、Drive など）を確かめて許可してください。

5. `gog auth list` にアカウントが出れば登録済みです。登録済みのアカウントはそのまま使います。
6. 次は **`/module-4-google-auth`** で Gmail と Calendar の疎通を試しましょう。

## 安全の決まり

- メール送信、予定作成、ファイル変更の前に内容を見せ、承認をもらってください。
- 対象のアカウントと期間を絞って取得します。全カレンダーや全メールは一覧に出しません。

## 参照

- コース: `slideId=lesson-4-1-gcp`（例: `/ja/course/module-4?slideId=lesson-4-1-gcp`）
