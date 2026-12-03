# mv-composer プロジェクト設定

## Remotion動画制作ルール

### 必須チェックリスト（レンダリング後）
1. **黒フレーム**: シーン遷移境界でopacity=0にならないこと。blur-onlyトランジション推奨
2. **テキスト改行**: テロップ・名前が意図せず改行されていないか（QAフレームで確認）
3. **BGMフェードアウト**: 動画末尾で必ず3秒以上かけてフェードアウト。ブツ切り厳禁
4. **SE音ハメ**: エンディングに重い効果音を安易に入れない。BGMビートに合わせる
5. **人物の顔切れ**: `objectPosition: "top center"` でポートレートの顔が切れないこと
6. **QAフレーム抽出**: `ffmpeg -ss {秒} -i output.mp4 -frames:v 1 qa.png` で各シーン目視確認

### トランジションルール
- **クロスフェード必須**: フェーズ間は XFADE=10フレーム(0.33秒)のオーバーラップ + CrossFadeWrap (opacity fade + scale 1.0→1.03) で繋ぐ
- **白フラッシュは補助のみ**: opacity 0.2以下。0.5超のハードフラッシュはぶつ切り感が出るので禁止
- **Sequence offset計算**: `acc += frameDurations[i] - (i < last ? XFADE : 0)` でオーバーラップ分を差し引く
- **最初のフェーズはfade-inスキップ、最後のフェーズはfade-outスキップ**

### コード規約
- 絵文字をアイコンとして使わない（SVGかnanobanana画像を使う）
- テキスト視認性: 写真上テキストは4層textShadow（LEADERS_SHADOW）を使う
- 情報過多を避ける: テロップ3つ以上ならテキスト専用画面→写真画面のフェード切替で分離
- グリッドモザイク: 大人数感は8×5=40セル以上。カスケード完了はBGMビートに合わせて逆算
- spring設定: ふわっと登場は `damping: 14-16, mass: 0.5, stiffness: 100-180`

### UI演出ルール（PersonalPMODemo v3で確立）
- **Claude Code UI色**: 紫ではなく**黒**。背景 `rgba(15,15,15,0.8)` / `rgba(20,20,20,0.9)`、アクセント `#D97757`（Claude orange）、スピナー stroke `#D97757`
- **ブランドアイコン統一**: 同一ブランドの派生アイコン（github-actions, github-issues等）は**親ブランドのアイコン（github.svg）に統一**。独自デザインを作らない
- **SVG図の中央配置**: フルスクリーンSVG図は `viewBox` 中央（960px @1920幅）を基準に配置。目視で左寄り/右寄りになっていないか QAフレームで必ず確認
- **UI要素の垂直中央化**: Slack/Gmail等のモックUIは `justifyContent: "center"` で垂直中央に。上寄せは違和感が出る
- **サイドバー+メインのレイアウト**: サイドバー幅は240-260px。フォントサイズはワークスペース名20px、チャンネル名16px、メッセージ本文18px以上
- **スライドサムネイル**: McKinseyコンサル風（ネイビー `#003366` ベース + 白テキスト + `#00A3E0` アクセント）。円グラフ/棒グラフ/ウォーターフォールなど図解バリエーションを入れる
- **ワークフロー可視化**: GitHub Actions風UIで jobs をstagger表示。spinner→green check の遷移 + "All done" バナーで完了感を演出

### テロップ品質ルール（v26-v29で確立）
- **級数統一**: 同カテゴリのテロップは同一fontSize。バラバラ禁止（例: 全テロップ80px統一）
- **表示時間**: 1行=1.5秒以上、2行=2秒以上、3行=2.5秒以上。読めないテロップは無意味
- **常時表示 vs 順序表示**: ブランド名+サブタイトル（2-3行）→常時表示+左揃え。ストーリー性→順序表示
- **フェーズ遷移の残留防止**: `sf > 8 && opacity: interpolate(sf, [8, 18], [0, 1])` でdelay+fade-in

### レイアウト品質ルール
- **フォーカスズーム見切れ防止**: scale>1.1の端要素には`translateX`補正を追加
- **写真枚数**: gridの2倍用意（前半grid用+後半heroスライドショー用）
- **BrandTextScreen**: `whiteSpace: "pre-line"` で改行対応

### コンテンツ品質ルール（TaxAccountantDemo v15-v20で確立）
- **ロゴ画像必須**: サービス名はテキストではなく実ロゴ画像（SVG推奨）を使う。公式ロゴを先に探す
- **spring振れ防止**: ロゴ・タイトル・価格など静止すべき要素にはspringではなくinterpolateを使う。springはカード登場やボタンpop-inなど弾み感が欲しい場面のみ
- **データリアリティ**: ダミーデータは実在しそうな企業名・金額・科目を使う。リアリティが訴求力に直結
- **情報密度分離**: 1シーンにテーブル+チャート2つは詰め込みすぎ。scale>1.5の要素はposition:absoluteで座標明示（flex gapに頼らない）
- **キャプション重複排除**: 画面にテキストが大きく表示されるシーンはキャプション不要（二重表示になる）
- **大量感演出**: AI自動処理シーンは数の多さが重要。最低6カテゴリ×8アイテム。STAGGERを詰めて高速処理感を出す
- **チャットUI**: Claude Codeの価値はユーザー質問→AI回答のアニメーションで伝える。タイプライター効果+テーブル形式回答
- **訴求ストーリー**: 前半（痛み→解決策→デモ）→ 後半（成果数値→教育→価格→CTA）。価格は「含まれるもの」を先に出してから金額

### スプリットスクリーンデモ動画ルール（SfCliTerminalDemo/PptxWorkflowDemoで確立）
- **ターミナル表示位置**: 先頭にスペーサー（300-400px）を入れてコンテンツを下半分から開始。上端でテキストが動くと読みづらい
- **字幕フォントサイズ**: 最低54px。letterSpacing: 2以上。背景は`rgba(0,0,0,0.85)` + `backdropFilter: blur(16px)`
- **レビューコメント**: 長い日本語で具体的に（スライド番号+理由+改善提案）。英語の短い指摘は臨場感が出ない
- **アノテーション**: Figma風の吹き出し（番号ピン + ステムライン + テキストカード）。単なる丸ピンより情報量が多い
- **フィナーレ**: スプリットレイアウトをフェードアウトし、フルスクリーンで成果物を一覧表示（4x3グリッド等）。最後まで2パネルのままだと締まらない
- **スプリット遷移タイミング**: TRANSITION（100%→42%幅）はコンテンツが右パネルに出始める直前に。早すぎると左パネルが狭すぎて読みづらい
- **最後の字幕**: 機能説明ではなくメッセージ性のあるコピーで締める（例: 「PPTXを作る時代はおしまい。あなたはレビューしてAIが作る。」）
- **スクロール同期**: 左右パネルは独立スクロール（termScrollY / panelScrollY）。フェーズ切替のタイミングで両方が自然に追従すること

### BGM生成
- **Stable Audio 2.5**（推奨）: `fal-ai/stable-audio-25/text-to-audio` — 最大190秒一発生成。ジョイント問題なし
- **旧 stable-audio**: max 47秒。分割+crossfadeが必要で結合部が不自然になるため**非推奨**
- **代替**: Beatoven maestro（150秒、ライセンス済み）、CassetteAI（180秒、低コスト）
- **末尾フェードアウト**: `ffmpeg -af "afade=t=out:st={total-4}:d=4"` を必ず適用
- **Remotion --propsはdefaultPropsを上書きしない** → ファイル差替 or ffmpegで音声差替
- **プロンプト差別化**: テンポ・楽器・ジャンルを明確に変える。似たプロンプトは似た曲になる

### ナレーション生成（ElevenLabs TTS）
- **モデル**: `eleven_multilingual_v2` + Masa voice (StTDrGrPSyfaHGmzwXbj)
- **推奨設定**: `stability:0.70, similarity_boost:0.80, style:0.10, use_speaker_boost:true`
- **中国語発音混入対策**: 問題のある漢字はひらがなに置換して生成（税理士→ぜいりし、取引→とりひき等）
- **数字展開**: 金額・パーセント・日数はひらがなで書く（12,800円→いちまん にせん はっぴゃく えん）
- **発音QA必須**: Gemini 2.0 Flash で全クリップを書き起こし → 期待テキストと比較。1クリップでも不一致があれば再生成
- **atempo調整**: ナレーション尺 > シーン尺の場合 `ffmpeg -af "atempo=1.XX"`。**1.35倍が限界**、超える場合はテキスト短縮 or シーン延長
- **音量バランス**: ナレーション `volume={1.0-1.2}`, BGM `volume={0.18-0.25}`
- **キャプション整合**: NARRATIONのcaptionテキストは音声内容と一致させる（数値の%表記も統一）

### 多言語版 (i18n) 制作ルール（AgentCampOnboarding v11oで確立）

#### アーキテクチャ
- **React Context + useText() パターン**: `LangCtx = createContext<Lang>("jp")` + `useText = () => getText(useContext(LangCtx))`
- 各シーンコンポーネントは `React.FC` のまま、内部で `useText()` からテキスト取得。props経由（`t={t}`）とContext経由（`useText()`）を**混在させない**
- i18nテキストファイルは `compositions/xxxI18n.ts` に分離。`getText(lang)` で全テキストを返す
- Root.tsx で Composition 登録時に `lang: "en"` / `lang: "es"` と `narrationPrefix` を props で指定

#### テキスト・アセットの分離ポイント
- **ハードコード禁止**: 通貨記号（`&yen;`）、日付フォーマット（`日 4月13日`）、人名（田中→John Smith）をすべてi18nファイルに移動
- **画像アセットもi18n**: バナー画像パスを `designBannerImages: string[]` でi18n管理。日本語バナーと英語バナーを言語別に切替
- **定数配列はコンポーネント外に置かない**: i18n対象の定数配列（`BANNER_IMAGES` 等）はコンポーネント内で `const x = t.xxx` として取得

#### 変数シャドウイングに注意
- `.map((t, i) => ...)` のコールバック変数名が外側の `t`（OnboardingText）をシャドウする事故が頻発
- **ルール**: i18nテキストオブジェクトには `t` を使う。map コールバックには `row`, `item`, `entry` 等を使う

#### ナレーション多言語化
- **EN/ES**: ElevenLabs `eleven_multilingual_v2` + Caleb voice (`AaOhDHYJ1XLZk74lXhdE`, official replacement for expiring Chris) — 英語・スペイン語両方対応
- **JP**: Masa voice (`StTDrGrPSyfaHGmzwXbj`)
- **Voice ID は完全な文字列を使う**: 切り詰めると ElevenLabs API が 404 を返す（`AaOhDHYJ1XLZ` NG → `AaOhDHYJ1XLZk74lXhdE` OK）
- EN/ES のナレーションは具体的金額を避け一般表現にすると、価格変更時にナレーション再生成が不要
- Gemini QA は全言語・全クリップ必須。EN/ES でも意味が変わっていないか書き起こし確認

#### 自律レビューループの運用
- ナレーション生成 → `narration-qa` スキルで QA → NG があれば原稿修正 → 再生成 → 再QA を **max 3ラウンド自動実行**
- レンダリング → `motion-review` スキルで品質チェック → P1 があれば自動修正 → 再レンダリング → 再レビュー を **max 3ラウンド自動実行**
- 複数エージェントが同一ファイルを同時編集するとコンフリクトする。**1ファイル = 1エージェント** を厳守

### ファイル保全ルール
- 大きな変更は早めにfeature branchでcommit（linter巻き戻し対策）
- レンダリング前に `grep sectionDurations` で値が期待通りか確認
- レンダリング出力サイズが大幅に変わったら巻き戻しを疑う

### 出力先
- レンダリング出力: `out/` ディレクトリ
- QAフレーム: `data/qa_v{N}/` ディレクトリ
