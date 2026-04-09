---
name: Marp Slide Generator
description: 一貫したデザイン規則に沿った見栄えの良いMarpスライドを作成・編集するための自己完結型スキル
---

# Marpスライド作成ガイド

このファイルは、AIエージェントがMarpスライドを生成・編集する際に準拠すべき「思考プロセス・基本ルール」および「CSS構造・レイアウト定義」をまとめたスキルファイルです。

## 🤖 AIエージェントへの指示 (CRITICAL INSTRUCTIONS)

スライドを生成する際は、以下のルールを**必ず**厳守して実行してください。

1. **スライド全体の統一感維持と配置ルール**:
   - スライド全体のデザインの統一感を維持してください。
   - **タイトルページ (`lead`)** や **章の切り替えページ (`divider`)** など独立したトピックの区切りのページは、必ず上下方向中央寄せとしてください。
   - **それ以外の一般的なコンテンツページ（本文ページ）は、デフォルトの仕様である上部寄せ（上寄せ）** にしてください（後述の `center` クラスを無闇に適用してはいけません）。
2. **適切な情報量とスライドの分割**:
   - 1スライドに文字や箇条書きを詰め込みすぎないようにしてください。文字数や情報量が多すぎる場合は、内容を適切に要約するか、スライドを複数ページに分割してください。
   - どうしても情報が多くなる場合は、構成を見直すか、Marp独自の `<!-- fit -->` などを用いて文字サイズ調整を検討してください。
3. **MarkdownとHTMLの混在に関する絶対ルール**:
   - `<div class="box-yellow">` や `<div class="container">` などのHTMLコンポーネントを使用し、その中にリストなどのMarkdownを記述する場合は、HTMLタグとMarkdownコンテンツの間に**必ず空行**を入れてください。空行がないとMarpで正しくレンダリングされません。

---

## 🎨 スライド構造とテーマ設定 (フロントマター)

新しくスライドを作成する場合、スライド全体の先頭に以下のFrontmatterを記述し、CSS変数を活用したスタイル定義を完全に適用してください。

```markdown
---
marp: true
theme: default
style: |
    /* @theme ai-lecture */
    @import 'default';
    
    :root {
        --text-main: #333333;
        --bg-main: #ffffff;
        --color-primary: #1a237e;     /* 基本の青色 */
        --color-accent: #e65100;      /* サブタイトル用オレンジ系 */
        --color-strong: #d32f2f;      /* 強調の赤色 */
        --bg-dark: #0d1b2a;           /* ダークブルー背景 */
        --bg-ribbon: #e4d058;         /* 黄色いリボン背景 */
        --bg-yellow: #fff59d;         /* 黄色背景 */
        --bg-lightblue: #e3f2fd;      /* 薄い青色背景 */
        --box-bg: #fff9c4;            /* 黄色ボックス背景 */
        --box-border: #ffb300;        /* 黄色ボックス枠線 */
    }

    /* ベースのスライド設定 */
    section {
        font-family: 'Helvetica Neue', 'Arial', 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', 'Meiryo', sans-serif;
        font-size: 30px;
        color: var(--text-main);
        background-color: var(--bg-main);
        display: flex;
        flex-direction: column;
        justify-content: flex-start; /* 基本は上寄せ */
    }
    
    /* 見出しの設定 */
    h1, h2, h3, h4, h5, h6 { color: var(--color-primary); }
    
    h1 {
        font-size: 50px;
        text-align: center;
        margin-top: 5px; margin-bottom: 5px;
    }
    
    h2 {
        font-size: 40px;
        border-bottom: 2px solid var(--color-primary);
        padding-bottom: 10px;
        margin-top: 5px; margin-bottom: 15px;
    }
    
    h3 {
        font-size: 32px;
        color: var(--color-accent);
        margin-top: 5px; margin-bottom: 10px;
    }
    
    /* 箇条書きの設定 */
    ul, ol { margin-top: 10px; }
    li { margin-bottom: 10px; }
    
    /* 強調テキスト */
    strong { color: var(--color-strong); }
    .bold { font-weight: bold; }
    .bold-blue { font-weight: bold; color: var(--color-primary); }
    .bold-red { font-weight: bold; color: var(--color-strong); }
    
    /* --- カスタムクラス定義 --- */
    
    /* タイトルスライド用 (上下中央寄せ) */
    section.lead {
        background-color: var(--bg-dark);
        color: var(--bg-main);
        text-align: center;
        justify-content: center; /* タイトルは中央寄せ */
    }
    section.lead h1 { color: var(--bg-main); font-size: 60px; margin-bottom: 20px; }
    section.lead h2 { color: #82b1ff; border: none; font-size: 36px; }
    
    /* 章区切りスライド用 (上下中央寄せ) */
    section.divider {
        background-color: var(--bg-dark);
        color: var(--bg-main);
        text-align: center;
        justify-content: center; /* 章区切りは中央寄せ */
        padding: 0;
    }
    section.divider h1 {
        background-color: var(--bg-ribbon);
        color: var(--bg-dark);
        padding: 30px 0; width: 100%; margin: 0; font-size: 55px;
    }
    
    /* 背景色スライド用 */
    section.yellow { background-color: var(--bg-yellow); }
    section.yellow h2 { border-bottom-color: var(--color-accent); color: var(--text-main); }
    section.lightblue { background-color: var(--bg-lightblue); }

    /* 特定のページだけ例外的に中央寄せにするクラス */
    section.center { justify-content: center; }

    /* --- HTMLコンポーネント用スタイル --- */

    .box-yellow {
        border: 4px solid var(--box-border);
        background-color: var(--box-bg);
        padding: 0px 10px 0px 10px; 
        border-radius: 12px;
        margin-bottom: 10px; margin-top: 0px;
        color: var(--text-main);
    }

    .container { display: flex; }
    
    .col {
        flex: 1;
        border: 4px solid var(--box-border);
        background-color: var(--box-bg);
        padding: 20px 25px;
        border-radius: 12px;
        margin-bottom: 20px; margin-right: 20px;
        color: var(--text-main);
    }
---
```

## 🏗️ ユースケース別レイアウトパターン例

スライド間の区切りは `---` を使用します。

### パターン1: 2段組レイアウト（メリット・デメリットなどの比較用途）
情報を2つの軸で対比させたいときに使用します。

```html
---
## 比較：2段組レイアウト

<div class="container">

<div class="col">
<strong>メリット</strong>

* プライバシー保護
* 自由なカスタマイズ
</div>

<div class="col">
<strong>デメリット</strong>

* 高スペックなPCが必要
* 構築に手間がかかる
</div>

</div>
```
*(注意: `<div class="col">` の下の空行は必ず挿入すること)*

### パターン2: 3段組レイアウト（ステップ解説や選択肢の網羅など）
3つの要素を並べたい場合にも `container` と `col` を同様に使用できます（自動で幅が等分されます）。

```html
---
## 手順：3段組レイアウト

<div class="container">

<div class="col">
<strong>Step 1</strong>

* 準備と初期配置
</div>

<div class="col">
<strong>Step 2</strong>

* モデルのダウンロード
</div>

<div class="col">
<strong>Step 3</strong>

* 実行と検証
</div>

</div>
```

### パターン3: 黄色ボックス（重要なメッセージのハイライト）
特定のメッセージや用語解説、警告などに使用します。

```html
---
## なぜAIは嘘をつくのか？

<div class="box-yellow">

### ハルシネーション（幻覚）とは
<p></p>

**ハルシネーションとは**
「LLMが、誤った情報をさも事実であるかのように回答する現象」
※英語の「hallucination (幻覚・幻影)」に由来
</div>
```

### パターン4: 画像の配置（中央・左右）
図や画像を挿入する際のMarp特有の記法や、コンテナを活用したレイアウト例です。

**1. 画像を中央に配置する**
単独の画像を中央に大きく見せたい場合に使用します。
```markdown
---
<!-- _class: center -->
## 中央画像スライド

![w:600](image.png)
```

**2. 画面を左右に分割（背景画像として配置）**
片側に大きく画像を表示し、もう片側にテキストを置く、Marpならではのスマートな記法です。
```markdown
---
## テキストと画像の左右分割
この文章は左側に表示されます。

![bg right:45%](image.png)
```
*(`![bg right:割合]` で右側に、`![bg left:割合]` で左側に画像が配置されます。)*

**3. container 内でテキストと画像を並べる**
枠付きのカラム内で画像を扱いたい場合に使用します。
```html
---
## コンテナを使った画像配置

<div class="container">

<div class="col">
<strong>解説</strong>

* 画像の補足説明
* リストでの列挙
</div>

<div class="col" style="text-align: center; border: none; background-color: transparent;">

![w:100%](image.png)
</div>

</div>
```

## ✒️ テキストのスタイル・装飾指定

- **強い強調（赤）**: Marpのパース崩れを防ぐため、`** **` ではなく必ずHTMLの `<span class="bold-red">強調テキスト</span>` または `<strong>強調テキスト</strong>` を使用してください。
- **汎用の太字**: `<span class="bold">太字のテキスト</span>`
- **青色の太字**: `<span class="bold-blue">青い太字のテキスト</span>`

## 🏷️ 見出しの使い分けルール

- `#` (H1): スライドの**大タイトル**。（中央配置、文字が大）
- `##` (H2): スライドごとの**メインタイトル**。（左寄せ、下線付きの青色）
- `###` (H3): スライド内部の**サブタイトル**。（左寄せ、オレンジ色）
