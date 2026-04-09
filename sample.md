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

<!-- _class: lead -->
# AIスライド生成 活用ガイド
## Marp Slide Generator サンプル集

---

<!-- _class: divider -->
# 1. 段組みレイアウト

---

## 比較：2段組レイアウト

<div class="container">

<div class="col">
<strong>メリット</strong>

* 情報の配置が分かりやすい
* 大項目の比較が容易
* 視認性が向上する
</div>

<div class="col">
<strong>デメリット</strong>

* 文字数が多すぎるとはみ出す
* 横幅の制約がある
* レイアウト調整が必要な場合も
</div>

</div>

---

## 手順：3段組レイアウト

<div class="container">

<div class="col">
<strong>Step 1</strong>

* 要件定義
* プロンプト設計
</div>

<div class="col">
<strong>Step 2</strong>

* AIによる生成
* レイアウト最適化
</div>

<div class="col">
<strong>Step 3</strong>

* Marpでプレビュー
* PDF/PPTXへ出力確認
</div>

</div>

---

<!-- _class: divider -->
# 2. 強調と画像・図の配置

---

## 重要なメッセージのハイライト

<div class="box-yellow">

### ハルシネーション（幻覚）に関する注意
<p></p>

**ハルシネーションとは**
「LLMが、誤った情報をさも事実であるかのように回答する現象」
AIの出力したスライド内容には、必ず人間の目によるファクトチェックが必要です。
</div>

スライドでは、<strong>重要なキーワード</strong>や、<span class="bold-blue">青色で視線を誘導したい箇所</span>に色付けを行うことで、聴衆の理解を高められます。

---

## コンテナを使った画像配置

<div class="container">

<div class="col">
<strong>レイアウト解説</strong>

* 左側に解説用テキスト
* 右側に単独の画像
* リストと組み合わせると読みやすい
</div>

<div class="col" style="text-align: center; border: none; background-color: transparent;">

![w:100%](sample_slide_image.png)
</div>
</div>

---

## テキストと画像の左右分割 (背景指定)
<div class="box-yellow">
この文章は左側に表示されます。
背景画像として右側に配置するMarpの仕組みを利用し、境界なく画面を分割させることができます。

右側には `![bg right:45%]` として指定された画像領域が確保されます。
</div>

![bg right:45% w:200](sample_slide_image.png)

---

<!-- _class: yellow -->
## （おまけ）特定ページの背景色変更

このように一画面全体をハイライトしたい場合、`<!-- _class: yellow -->` や `<!-- _class: lightblue -->` を先頭に記述することで、そのページだけの背景色を変更できます。

特別なセクションやブレイクタイムの告知などに有効です。
