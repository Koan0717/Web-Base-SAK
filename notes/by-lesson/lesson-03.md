# 📗 第3回：[HTML/CSS] CSS まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第3回 確認問題](../../quiz/by-lesson/lesson-03-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] CSSの基本書式の理解
- [ ] セレクタの種類の把握
- [ ] classセレクタの指定方法

## 📘 HTML/CSS講座 基礎 / 2-4. CSSとは

> [📄 完全テキスト](../../text/html-css-basics/02-04-what-is-css.md) ｜ [📘 単元別ノート](../html-css-basics/02-04-what-is-css.md)

### 📌 単元要約

CSS（Cascading Style Sheets）は、HTMLの見た目やレイアウトを定義するスタイルシート言語です。基本構文は「セレクタ { プロパティ: 値; }」で構成され、インライン・内部・外部の3種類の指定方法があります。また、@charsetや@importといったディレクティブ、相対単位・絶対単位などの値の単位、キーワード・16進数・関数による色の指定方法を学びます。

### 📝 要点サマリー

- CSSはHTMLの見た目やレイアウトを定義する言語で、現在はバージョン番号ではなく機能ごとの「モジュール」として開発されている
- CSSの基本構文は「セレクタ」「プロパティ」「値」の3要素で構成される
- スタイルシートの指定方法は「インラインスタイル」「内部スタイルシート」「外部スタイルシート」の3種類がある
- CSSのコメントは /* と */ で囲み、複数行での記述も可能
- @charset はCSSファイルの文字コードを指定するディレクティブで、ファイルの先頭に記述する
- @import は外部スタイルシートを取り込むディレクティブだが、<link>タグより優先度が低くなる
- 値の単位には相対単位（em, ex, %）と絶対単位（px, in, cm, mm, pt, pc）の2種類がある
- 色の指定方法にはキーワード、16進数カラーコード（#RRGGBB）、関数（rgb, rgba, hsl, hsla）の3種類がある

### 💻 重要コマンド・コード例

**ページ4（CSSの基本（基本構文））**

```
セレクタ {プロパティ: 値;}
p {color: blue; /* テキストの色を青にする */}
```

**ページ5（CSSの基本（スタイルシートの指定方法））**

```
<p style="color: blue; font-size: 16px;">青い16pxのテキストです。</p>
```

**ページ5（CSSの基本（スタイルシートの指定方法））**

```
<head>
  <style> p {color: blue;  font-size: 16px;}</style>
</head>
<body><p>青い16pxのテキストです。</p></body>
```

**ページ6（CSSの基本（外部スタイルシートの例））**

```
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body><p>青い16pxのテキストです。</p></body>
```

**ページ6（CSSの基本（外部スタイルシートの例））**

```
p { color: blue; font-size: 16px;}
```

**ページ7（CSSの基本（コメント））**

```
/* ここはコメント部分です。
 コメントは複数行でOKです。
*/
p { color: gray; text-align: right; }
```

**ページ8（CSSの基本（ディレクティブ：@charset））**

```
/* charset.css */
@charset "UTF-8";
body {
  background-color: #f0f0f0;
  color: #333;
}
```

**ページ9（CSSの基本（ディレクティブ：@import））**

```
/* import.css */
@import url("cascarding.css");
body {
  background-color: #f0f0f0;
  color: #333;
}
```

**ページ12（CSSの構造（CSSでの色の指定方法））**

```
p {color: red;/* 赤 */ background-color: blue; /* 青 */ }
```

**ページ12（CSSの構造（CSSでの色の指定方法））**

```
h1 {color: #ff0000; /* 赤 */ background-color: #00ff00; /* 緑 */}
```

**ページ12（CSSの構造（CSSでの色の指定方法））**

```
h1{color: rgb(255, 0, 0); /* 赤 */}
h2{background-color: rgba(0, 0, 255, 0.5); /* 半透明の青 */}
h3{color: hsl(240, 100%, 50%); /* 青 */}
h4{background-color: hsla(120, 100%, 50%, 0.3); /* 半透明の緑 */}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| CSS (Cascading Style Sheets) | HTMLの見た目やレイアウトを定義するスタイルシート言語。 |
| セレクタ | CSSでスタイルを適用する対象のHTML要素を指定する部分。 |
| プロパティ | どのスタイル（色、文字サイズなど）を変更するかを指定する項目。 |
| インラインスタイル | HTML要素のstyle属性に直接スタイルを記述する指定方法。 |
| 内部スタイルシート | HTMLのhead要素内にstyle要素を記述してページごとにスタイルを指定する方法。 |
| 外部スタイルシート | 別ファイル（.css）にスタイルを記述し、head要素内のlink要素で読み込む方法。複数ページで共有できる。 |
| @charset | CSSファイルの文字エンコーディング（文字コード）を指定するディレクティブ。ファイルの先頭に記述する。 |
| @import | 別ファイルの外部スタイルシートを取り込むためのディレクティブ。 |
| 相対単位 (em / ex / %) | 基準となる要素のフォントサイズや親要素の値などに対する相対的な大きさで指定する単位。 |
| 絶対単位 (px / pt / cm など) | ピクセルや物理的な長さなど、固定の基準で大きさを指定する単位。 |
| 16進数カラーコード (Hex) | #RRGGBB形式で赤・緑・青の値を16進数で指定する色の表現方法。 |
| rgba() / hsla() | 色に加えて透明度（アルファ値：0〜1）を指定できるCSSの色関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-5. セレクタの種類

> [📄 完全テキスト](../../text/html-css-basics/02-05-selector-types.md) ｜ [📘 単元別ノート](../html-css-basics/02-05-selector-types.md)

### 📌 単元要約

CSSのセレクタは、どのHTML要素にスタイルを適用するかを指定する仕組みです。基本となる「要素」「クラス（.）」「ID（#）」の使い分けに加え、全称セレクタ・属性セレクタ・子孫/子/隣接セレクタなどの結合子、さらに要素の状態に応じた「擬似クラス（:）」と要素の特定部分に適用する「擬似要素（::）」を学びます。

### 📝 要点サマリー

- セレクタがスタイルを適用する基本対象は「要素」「クラス」「ID」の3種類
- クラスセレクタは名前の前に「.」（ドット）を付け、複数要素に共通スタイルを適用できる
- IDセレクタは名前の前に「#」（シャープ）を付け、ページ内で一意に識別する要素に適用する
- 複数のセレクタはカンマ（,）で区切り、複数のプロパティと値はセミコロン（;）で区切る
- 子孫セレクタ（空白）、子セレクタ（>）、隣接セレクタ（+）で要素間の階層や位置関係を指定できる
- 擬似クラス（:hover, :focus, :first-child など）は要素の状態や条件に応じてスタイルを適用する
- 擬似要素（::before, ::after, ::first-line など）は要素の特定の部分にスタイルやコンテンツを適用する

### 💻 重要コマンド・コード例

**ページ3（セレクタとは（CSSの構成要素））**

```
セレクタ {プロパティ: 値;}
p {color: blue; /* テキストの色を青にする */}
```

**ページ4（セレクタとは（要素にスタイルを適用する例））**

```
<!-- attribute.html -->
<!DOCTYPE html>
<html>
<head>
  <style>h1,h2 {background-color: yellow ; font-weight: bold;}</style>
</head>
<body>
  <h1>この見出しはハイライトされています。</h1>
  <h2>この見出しもハイライトされます。</h2>
</body>
</html>
```

**ページ6（セレクタとは（クラスにスタイルを適用する例））**

```
<!-- class_attribute.html -->
<!DOCTYPE html>
<html>
<head>
  <style>.highlight {background-color: yellow;font-weight: bold;}</style>
</head>
<body>
  <p class="highlight">この段落はハイライトされています。</p>
  <p>この段落は通常のテキストです。</p>
  <p class="highlight">こちらの段落もハイライトされています。</p>
</body>
</html>
```

**ページ8（セレクタとは（IDにスタイルを適用する例））**

```
<!-- id_attribute.html -->
<!DOCTYPE html>
<html>
<head>
  <style>#special {background-color:lightblue;}</style>
</head>
<body>
  <p id="special">この段落は特別なスタイルが適用されています</p>
  <p>これは通常の段落です。</p>
</body>
</html>
```

**ページ11（セレクタの種類①）**

```
p {color:blue;}
* {color:blue;}
p.sample {color:blue;}
div#sample {color:blue;}
a[target] {color:blue;}
a[target="_blank"]{color:blue;}
h1, h2 {color:blue;}
p strong {color:blue;}
p > strong {color:blue;}
h1 + p {color:blue;}
```

**ページ12（セレクタの種類②）**

```
a:link {color:blue;}
a:visited {color:blue;}
a:hover {color:blue;}
a:active {color:blue;}
input:focus {background:blue;}
p:lang(en) {color:blue;}
p:first-child {color:blue;}
p::first-line {color:blue;}
p::first-letter {color:blue;}
blockquote::before {content:"『";}
blockquote::after {content:"』";}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 要素型セレクタ | HTMLの要素名（p, h1など）を指定して該当するすべての要素にスタイルを適用するセレクタ。 |
| 全称セレクタ (*) | ページ内のすべての要素を対象とするセレクタ。 |
| classセレクタ (.クラス名) | class属性を持つ要素にスタイルを適用するセレクタ。複数要素で共有できる。 |
| idセレクタ (#id名) | id属性を持つ一意の要素にスタイルを適用するセレクタ。 |
| 属性セレクタ ([属性名]) | 特定の属性や属性値を持つ要素（例: a[target="_blank"]）を対象とするセレクタ。 |
| 子孫セレクタ (A B) | 要素Aの下の階層にあるすべての子孫要素Bにスタイルを適用するセレクタ。 |
| 子セレクタ (A > B) | 要素Aの直下の階層にある子要素Bのみにスタイルを適用するセレクタ。 |
| 隣接セレクタ (A + B) | 要素Aの直後に隣接している兄弟要素Bにスタイルを適用するセレクタ。 |
| 擬似クラス (:hover など) | 要素の特定の状態（カーソルが乗っている、訪問済み、フォーカス中など）や条件に基づいてスタイルを適用するセレクタ。 |
| 擬似要素 (::before など) | 要素の特定の部分（最初の一行、最初の一文字、要素の直前・直後など）にスタイルを適用するセレクタ。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-6. CSSの優先度とカスケード

> [📄 完全テキスト](../../text/html-css-basics/02-06-css-specificity-and-cascade.md) ｜ [📘 単元別ノート](../html-css-basics/02-06-css-specificity-and-cascade.md)

### 📌 単元要約

CSSのカスケードは、複数のスタイルルールが競合した際にどれを適用するかを決める仕組みです。優先順位は「!important」→「セレクタの詳細度 (a,b,c,d)」→「読み込み順（後勝ち）」の基準で決定されます。また、親要素のスタイルが子要素に引き継がれる「継承」の仕組みと、border・margin・paddingのように継承されないプロパティの違いを学びます。

### 📝 要点サマリー

- カスケードとは、複数のCSSルールが競合したときに適用されるスタイルを決定する仕組み
- カスケードの判断基準は「!important」「セレクタの詳細度」「読み込み順」の3つ
- !important が付いたスタイルは他のどのスタイルよりも最優先される
- セレクタの詳細度は (a: インライン, b: ID, c: クラス/属性/擬似クラス, d: タグ/擬似要素) の4つの数値で表される
- 詳細度が同じ場合は、後から読み込まれた（後に記述された）スタイルが優先される
- CSSの継承とは、親要素のスタイル（font-size, text-align, colorなど）が子要素に引き継がれる仕組み
- margin・padding・border などのレイアウト系プロパティは子要素に継承されない

### 💻 重要コマンド・コード例

**ページ4（カスケードとは（!importantによるスタイルの優先））**

```
<!-- important.html -->
<!DOCTYPE html>
<html>
<head>
  <style>
    .example {color: red !important;}
    .example {color: blue;}
  </style>
</head>
<body>
  <p class="example">この段落は、exampleクラスです。</p>
</body>
</html>
```

**ページ7（カスケードとは（セレクタの詳細度によるスタイルの優先））**

```
<!-- specificity.html -->
<!DOCTYPE html>
<html>
<head>
  <style>
    .example {color: blue; /* クラスセレクタ */}
    #example {color: green; /* IDセレクタ */}
    p.example {color: orange; /* タグセレクタ＋クラスセレクタ */}
    p#example {color: orange; /* タグセレクタ＋クラスセレクタ */}
  </style>
</head>
<body>
  <p class="example" id="example">この段落は、exampleクラスです。</p>
</body>
</html>
```

**ページ9（カスケードとは（読み込み順））**

```
<!-- cascadeorder.html -->
<!DOCTYPE html>
<html>
<head>
  <style>
    .example {color: red;}
    .example {color: blue;}
  </style>
</head>
<body>
  <p class="example">この段落は、exampleクラスです。</p>
</body>
</html>
```

**ページ12（継承とは）**

```
* {
  font-size: 20px;
}
body {
  text-align: center;
  border:solid;
}
p {
  color: red;
}
```

**ページ13（継承とは（継承の例））**

```
<!-- inheritance.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>継承の例</title>
  <style>
    * {font-size: 20px;}
    body {text-align: center; border:solid;}
    p {color: red;}
    .test{color:green;}</style>
</head>
<body>
  <h1>テスト</h1><p>テスト</p><p class="test">テスト</p>
</body>
</html>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| カスケード (Cascade) | 複数のCSSルールが同じ要素に対して競合したとき、どのスタイルを適用するかを決定するルール。 |
| !important | プロパティ値の末尾に付けることで、他のどのスタイルよりも最優先で適用させる指定。 |
| セレクタの詳細度 (Specificity) | セレクタの具体性を (a,b,c,d) の4つの数値で評価し、優先順位を決める指標。 |
| 読み込み順（後勝ち） | 同じ詳細度のルールが複数ある場合、後から読み込まれた・後に記述されたスタイルが優先される原則。 |
| 継承 (Inheritance) | 親要素に指定したスタイルが、その子要素にも自動的に引き継がれるCSSの仕組み。 |
| 非継承プロパティ | margin・padding・border など、親要素に指定しても子要素には引き継がれないプロパティ。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-7. コンテンツカテゴリとボックスモデル

> [📄 完全テキスト](../../text/html-css-basics/02-07-content-categories-and-box-model.md) ｜ [📘 単元別ノート](../html-css-basics/02-07-content-categories-and-box-model.md)

### 📌 単元要約

HTML5では要素の役割や子要素のルールを定義する7つの「コンテンツカテゴリ」が用意されており、従来のインライン要素・ブロック要素の性質も引き継がれています。また、HTML/CSSでレイアウトとサイズを管理する基本概念「ボックスモデル」は、内側からコンテンツ・パディング・ボーダー・マージンの4層で構成されます。

### 📝 要点サマリー

- コンテンツカテゴリは、要素が含むコンテンツの種類と子要素を定義するHTML5の分類（主に7種類）
- 7つのカテゴリ：フロー、フレージング、インタラクティブ、埋め込み、メタデータ、ヘディング、セクショニング
- インライン要素（span, a など）はテキストと同じ行内に並び、他のインライン要素を含めることができる
- ブロック要素（div, p, h1〜h6 など）は新しい行から独立したブロックとして表示され、ブロック要素・インライン要素の両方を含めることができる
- ボックスモデルは各HTML要素を矩形のボックスとして扱い、レイアウトとサイズを管理する概念
- ボックスモデルは内側から「コンテンツ（width/height）」「パディング（padding）」「ボーダー（border）」「マージン（margin）」の4層で構成される

### 💻 重要コマンド・コード例

**ページ6（コンテンツカテゴリとは（インライン要素とブロック要素の例））**

```
<!-- inline_block.html -->
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>インライン要素とブロック要素の違い</title>
  <style>.block {background-color: lightblue;}.inline {background-color: lightgreen;}</style>
</head>
<body>
  <h2>ブロック要素の例</h2>
  <div class="block">ブロック要素1</div>
  <div class="block">ブロック要素2</div>
  <h2>インライン要素の例</h2>
  <span class="inline">インライン要素1</span><span class="inline">インライン要素2</span>
</body>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| コンテンツカテゴリ | HTML5で要素のタイプや役割、含められる子要素を定義する7つの分類グループ。 |
| フローコンテンツ | 文書の本文に含まれるほとんどの要素（<p>, <div>, <header> など）。 |
| フレージングコンテンツ | 段落内のテキストやインライン要素（<span>, <a>, <strong> など）。 |
| セクショニングコンテンツ | 文書をセクションに分ける要素（<section>, <article>, <nav> など）。 |
| インライン要素 | テキストと同じ行内に並んで表示される要素。他のインライン要素を含むことができる。 |
| ブロック要素 | 新しい行から独立したブロックとして表示される要素。他のブロック要素やインライン要素を含むことができる。 |
| ボックスモデル | HTMLの各要素を矩形のボックスとして扱い、レイアウトやサイズを管理するCSSの基本概念。 |
| パディング (padding) | コンテンツ領域とボーダー（境界線）の間にある内側の余白。 |
| ボーダー (border) | パディングとマージンの間にある要素の境界線。 |
| マージン (margin) | ボーダーと他の要素やページ端との間にある外側の余白。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 4. 様々なCSSプロパティ

> [📄 完全テキスト](../../text/html-css-basics/04-various-css-properties.md) ｜ [📘 単元別ノート](../html-css-basics/04-various-css-properties.md)

### 📌 単元要約

CSSで頻繁に使用するプロパティを「テキスト・フォント」「背景」「ボックス（サイズ・余白・境界線）」「配置（position・float・clear・display）」の4つのカテゴリに分けて体系的に学ぶ単元です。ボックスモデルの仕組みやショートハンド記述、各プロパティの値による表示の違いをコード例と実行結果を通じて理解できます。

### 📝 要点サマリー

- テキスト関連：text-align（文字揃え）、line-height（行高）、text-indent（段落1行目の字下げ）、color（キーワード・Hex・rgb/rgba/hsl/hsla）
- フォント関連：font-style（italicとobliqueの違い）、font-weight（400=normal, 700=bold）、font-size、font-family（優先順）、ショートハンドの font
- 背景関連：background-color、background-image、background-size（auto/cover/contain）、background-position、background-repeat、ショートハンドの background
- ボックスモデルは内側から「コンテンツ → パディング → ボーダー → マージン」の4層構造で構成される
- box-sizing: content-box（デフォルト）はコンテンツ領域のみ、border-box はパディングとボーダーまでを width/height に含める
- max-width/max-height や min-width/min-height でレスポンシブ時の最大・最小サイズを制限できる
- margin（外側余白）・padding（内側余白）は4値指定で「上・右・下・左」の時計回りに指定する
- position の4値（static / relative / absolute / fixed）の基準位置の違いと、float / clear による回り込み制御
- display の block / inline / inline-block / none の違いと文書フローへの影響

### 💻 重要コマンド・コード例

**ページ5（テキストとフォントに関するプロパティ - text-alignプロパティの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>text-alignの使用例</title>
  <style>
    .left-align {text-align: left;}.right-align {text-align: right;}.center-align {text-align: center;}
  </style>
</head>
<body>
  <div class="left-align">このテキストは左揃えです。</div>
  <div class="right-align">このテキストは右揃えです。</div>
  <div class="center-align">このテキストは中央揃えです。</div>
</body>
</html>
```

**ページ8（テキストとフォントに関するプロパティ - line-heightとtext-indentの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>line-height と text-indent の使用例</title>
  <style>
    .styled-text {line-height: 1.8; text-indent: 2em;}
  </style>
</head>
<body>
  <p class="styled-text">行の高さ1.8倍、2em分インデント<br>最初の行のみインデント</p>
</body>
</html>
```

**ページ10（テキストとフォントに関するプロパティ - color）**

```
p {color: red;/* 赤 */ background-color: blue; /* 青 */ }
```

**ページ10（テキストとフォントに関するプロパティ - color）**

```
h1 {color: #ff0000; /* 赤 */ background-color: #00ff00; /* 緑 */}
```

**ページ10（テキストとフォントに関するプロパティ - color）**

```
h1{color: rgb(255, 0, 0); /* 赤 */}
h2{background-color: rgba(0, 0, 255, 0.5); /* 半透明の青 */}
h3{color: hsl(240, 100%, 50%); /* 青 */}
h4{background-color: hsla(120, 100%, 50%, 0.3); /* 半透明の緑 */}
```

**ページ11（テキストとフォントに関するプロパティ - colorプロパティの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>colorプロパティの使用例</title>
  <style>
    .blue { color: blue; }.green { color: #4CAF50; } .orange { color: rgb(255, 165, 0); }
  </style>
</head>
<body>
  <p class="blue">このテキストは青色で表示されます。</p>
  <p class="green">このテキストは緑色で表示されます。</p>
  <p class="orange">このテキストはオレンジ色で表示されます。</p>
</body>
</html>
```

**ページ17（テキストとフォントに関するプロパティ - font-styleとfont-weightの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>font-styleとfont-weightの使用例</title>
  <style>
    p.italic-bold-text {font-style: italic; font-weight: bold;}
    p.oblique-bold-text {font-style: oblique; font-weight: 500;}
  </style>
</head>
<body>
  <p class="italic-bold-text">このテキストは斜体で太字です (italic, bold) </p>
  <p class="oblique-bold-text">このテキストは傾斜体でサイズは500です (oblique, 500) </p>
</body>
</html>
```

**ページ20（テキストとフォントに関するプロパティ - font-sizeとfont-familyの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>font-size と font-family の使用例</title>
  <style>
    p.large-text {font-size: 24px;}
    p.serif-font {font-family: "Times New Roman", Times, serif;}
  </style>
</head>
<body>
  <p class="large-text">このテキストは大きいサイズ (24px) です。</p>
  <p class="serif-font">このテキストはセリフフォント (Times New Roman) です。</p>
</body>
</html>
```

**ページ22（テキストとフォントに関するプロパティ - font（ショートハンド））**

```
<!DOCTYPE html>
<html>
<head>
  <title>font プロパティの使用例</title>
  <style>p.custom-font {font: italic bold 16px/1.5 "Arial", sans-serif;}</style>
</head>
<body>
  <p class="custom-font">このテキストはカスタムフォントスタイルで表示されます。</p>
</body>
</html>
```

**ページ27（背景に関するプロパティ - background-color）**

```
<!DOCTYPE html>
<html>
<head>
  <title>background-colorプロパティの使用例</title>
  <style>
    .yellow-bg {background-color: yellow;}.blue-bg {background-color: #ADD8E6;}
  </style>
</head>
<body>
  <p class="yellow-bg">このテキストの背景色は黄色です。</p>
  <p class="blue-bg">このテキストの背景色は明るい青色です。</p>
</body>
</html>
```

**ページ29（背景に関するプロパティ - background-image）**

```
<!DOCTYPE html>
<html>
<head>
  <title>background-imageプロパティの例</title>
  <style>
    .image {background-image: url('./common/images/example.jpg') ; color:white ;}
  </style>
</head>
<body>
  <div class="image">背景画像が表示できます。</div>
</body>
</html>
```

**ページ31（背景に関するプロパティ - background-size (auto)）**

```
.image {
  background-image: url('画像のパス');
  background-size: auto;
  height: 1000px;
  width: 1000px;
}
```

**ページ32（背景に関するプロパティ - background-size (cover / contain)）**

```
.image {
  background-image: url('画像のパス');
  background-size: cover;
  height: 1000px; width: 1000px;
}
```

**ページ32（背景に関するプロパティ - background-size (cover / contain)）**

```
.image {
  background-image: url('画像のパス');
  background-size: contain;
  height: 1000px; width: 1000px;
}
```

**ページ34（背景に関するプロパティ - background-repeat (repeat)）**

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat;
  height: 1000px;
  width: 1000px;
}
```

**ページ35（背景に関するプロパティ - background-repeat (repeat-x / repeat-y)）**

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat-x;
  height: 1000px; width: 1000px;
}
```

**ページ35（背景に関するプロパティ - background-repeat (repeat-x / repeat-y)）**

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat-y;
  height: 1000px; width: 1000px;
}
```

**ページ37（背景に関するプロパティ - backgroundプロパティの使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>backgroundプロパティの例</title>
  <style>
    .image {
      background: url('./common/images/example.jpg') no-repeat center center / cover ;
      height: 1000px; width: 1000px; }
  </style>
</head>
<body>
  <div class="image"></div>
</body>
</html>
```

**ページ52（ボックスに関するプロパティ① - margin・paddingの使用例 (HTML)）**

```
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="UTF-8"><title>margin,paddingの指定</title>
  <link rel="stylesheet" href="./common/css/margin_padding.css" type="text/css">
</head>
<body>
  <div class="out"><div class="m1">margin 10px</div></div>
  <div class="out"><div class="m4">margin 10px 20px 30px 40px</div></div>
  <div class="out"><div class="p1">padding 10px</div></div>
  <div class="out"><div class="p4">padding 10px 20px 30px 40px</div></div>
  <div class="out"><div class="m1 p1">margin 10px & padding 10px</div></div>
</body>
</html>
```

**ページ53（ボックスに関するプロパティ① - margin・paddingの使用例 (CSS)）**

```
.m1{ width:100px; height:100px; background-color: orange; margin:10px}
.m4{ width:100px; height:100px; background-color:orange; margin:10px 20px 30px 40px}
.p1{ width:100px; height:100px; background-color:orange; padding:10px}
.p4{ width:100px; height:100px; background-color:orange; padding:10px 20px 30px 40px}
.out{ background-color:lightblue; margin-bottom:10px;}
```

**ページ56（ボックスに関するプロパティ① - border (HTML)）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8"><title>borderプロパティの使用例</title>
  <link rel="stylesheet" href="./common/css/border.css" type="text/css">
</head>
<body>
  <div class="border border-top">上部の枠線は4pxの破線（dashed）を適用</div>
  <div class="border border-bottom">下部の枠線は3pxの二重線（double）を適用</div>
  <div class="border border-left">左側の枠線は5pxの点線（dotted）を適用</div>
  <div class="border border-right">右側の枠線は6pxの溝線（groove）を適用</div>
</body>
</html>
```

**ページ57（ボックスに関するプロパティ① - border (CSS)）**

```
.border {margin: 20px;padding: 10px;border: 2px solid #333; }
.border-top {border-top: 4px dashed #ff5733; }
.border-bottom {border-bottom: 3px double #007bff; }
.border-left {border-left: 5px dotted #28a745; }
.border-right {border-right: 6px groove #ffc107; }
.border-rounded {border: 2px solid #6c757d;border-radius: 10px; }
```

**ページ65（ボックスに関するプロパティ② - positionプロパティの使用例 (HTML)）**

```
<!DOCTYPE html>
<html>
<head>
  <title>positionの使用例</title>
  <link rel="stylesheet" href="./common/css/position.css" type="text/css">
</head>
<body>
  <div class="default-box">このテキストは通常の文書の流れに従います。</div>
  <div class="relative-box">このテキストは通常の位置から相対的に配置されます。</div>
  <div class="absolute-box">このテキストは親要素を基準に配置されます。</div>
  <div class="fixed-box">このテキストは画面に固定されています。</div>
</body>
</html>
```

**ページ66（ボックスに関するプロパティ② - positionプロパティの使用例 (CSS)）**

```
.default-box {position: static; /* デフォルト（指定しない場合も同じ） */}
.relative-box {
  position: relative; top: 10px; left: 20px;
  /* 通常の位置からの相対的に移動(下に10px・右に20px)*/
}
.absolute-box {
  position: absolute; top: 50px; right: 10px;
  /* 親要素を基準に相対的に移動（親要素の上端から50px・親要素の右端から10px） */
}
.fixed-box {
  position: fixed; bottom: 0; left: 0;
  /* ビューポートを基準に移動（ビューポートの左下端） */
}
```

**ページ71（ボックスに関するプロパティ② - displayプロパティの使用例 (HTML)）**

```
<!DOCTYPE html>
<html>
<head>
  <title>displayプロパティの使用例</title>
  <link rel="stylesheet" href="./common/css/display.css" type="text/css">
</head>
<body>
  <div class="block-box">ブロック要素</div>
  <span class="inline-box">インライン要素1</span>
  <span class="inline-box">インライン要素2</span>
  <div class="inline-block-box">インラインブロック要素</div>
  <div class="none-box">この要素は非表示です</div>
</body>
</html>
```

**ページ72（ボックスに関するプロパティ② - displayプロパティの使用例 (CSS)）**

```
.block-box {
  display: block; background: lightblue; /* 幅全体を占有し改行する */
}
.inline-box {
  display: inline; background: lightgreen; /* 横に並ぶ */
}
.inline-block-box {
  display: inline-block; background: lightcoral; /* 横に並び幅・高さ指定可 */
}
.none-box {
  display: none; /* 非表示で文書フローに影響なし */
}
.flex-box {
  display: flex; justify-content: space-around; background: lightgray; /* 子要素を柔軟に配置 */
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| text-align | 行の文字揃えを指定するプロパティ。left（デフォルト）/ right / center / justify / start / end がある。 |
| line-height / text-indent | line-heightは行の高さを指定し、text-indentは段落の最初の行のインデント（字下げ）を指定する。 |
| color | 文字色を指定するプロパティ。キーワード（red等）、16進数（#ff0000）、関数（rgb/rgba/hsl/hsla）で指定可能。 |
| font-style / font-weight | font-styleは斜体（italic/oblique）、font-weightは文字の太さ（normal=400, bold=700など）を指定する。 |
| font-size / font-family / font | font-sizeは文字サイズ、font-familyは優先順付きフォント名を指定。fontは関連プロパティを1行でまとめるショートハンド。 |
| background-color / background-image | 要素の背景色および背景画像（url('パス')）を指定するプロパティ。 |
| background-size | 背景画像のサイズを指定。auto（元サイズ）、cover（領域全体を覆う）、contain（領域内に収める）がある。 |
| background-position / background-repeat | 背景画像の表示位置（top/center/bottom, left/center/right, px, %）と繰り返し（repeat/repeat-x/repeat-y/no-repeat）を指定。 |
| background | 背景に関する複数のプロパティ（画像・繰り返し・位置・サイズなど）をまとめて指定できるショートハンドプロパティ。 |
| ボックスモデル | HTML要素を内側から「コンテンツ・パディング・ボーダー・マージン」の4層構造の矩形ボックスとして扱う概念。 |
| width / height / max-* / min-* | コンテンツ領域の幅・高さ、および最大サイズ（max-width/max-height）・最小サイズ（min-width/min-height）を指定する。 |
| box-sizing | width/heightにどの領域まで含めるかを指定。content-box（デフォルト）はコンテンツのみ、border-boxはpaddingとborderを含む。 |
| margin / padding | marginはボーダーの外側の余白、paddingはボーダーの内側（コンテンツとの間）の余白を指定する。 |
| border / border-radius | borderは境界線の太さ・スタイル（solid/dashed/double/dotted/groove等）・色を指定。border-radiusは角の丸みを指定。 |
| position | ボックスの配置基準を指定。static（通常）、relative（本来の位置基準）、absolute（親要素基準）、fixed（ビューポート固定）。 |
| float / clear | floatはボックスを浮かせて他要素を回り込ませ、clearはその回り込みを解除するプロパティ。 |
| display | ボックスの種類を制御。block（全幅・改行）、inline（横並び・幅高さ不可）、inline-block（横並び・幅高さ可）、none（非表示）など。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 5. レイアウトデザインの基礎

> [📄 完全テキスト](../../text/html-css-basics/05-layout-design-basics.md) ｜ [📘 単元別ノート](../html-css-basics/05-layout-design-basics.md)

### 📌 単元要約

マルチデバイス対応の基本方式（レスポンシブデザイン・ダイナミックサービング・セパレートURL）と、meta viewportタグおよび@mediaルールによるレスポンシブデザインの実装手順を学ぶ単元です。さらに、2次元レイアウトを実現するCSS Grid（グリッドレイアウト）と、柔軟な1次元配置を行うFlexbox（フレキシブルレイアウト）の基本構造および主要プロパティを解説します。

### 📝 要点サマリー

- マルチデバイス対応の3方式（レスポンシブデザイン・ダイナミックサービング・セパレートURL）の違いとSEO・運用コストの特徴
- レスポンシブデザインの実装手順：① meta viewportタグの記述、② @mediaルールによるブレイクポイントごとのCSS記述
- レスポンシブレイアウトはリキッド・フレキシブル・グリッドの各レイアウト方式を組み合わせて実現する
- CSS Gridは行（row）と列（column）を同時に管理できる2次元レイアウトで、display: grid / inline-grid を親要素に指定する
- グリッドの基本構造：コンテナ・アイテム・ライン（正/負の番号）・トラック・セル・エリア
- grid-template-columns / grid-template-rows で列・行の数とサイズを指定し、justify-items / align-items でアイテムを整列する
- Flexboxは display: flex / inline-flex を親要素に指定し、主軸（main axis）と交差軸（cross axis）で配置を制御する
- flex-direction / flex-wrap で並び方向と折り返しを、order / flex-grow / flex-shrink でアイテムの表示順と伸縮比率を制御する

### 💻 重要コマンド・コード例

**ページ10（マルチデバイス対応とレスポンシブデザイン - レスポンシブデザイン）**

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**ページ11（マルチデバイス対応とレスポンシブデザイン - レスポンシブデザイン）**

```
/* スマートフォン用 */
@media (max-width: 600px) {
  body {font-size: 14px;}
}
/* タブレット用 */
@media (min-width: 601px) and (max-width: 1024px) {
  body {font-size: 16px;}
}
/* デスクトップ用 */
@media (min-width: 1025px) {
  body {font-size: 18px;}
}
```

**ページ21（グリッドレイアウト - グリッドに関するプロパティ）**

```
<div id="container"> <!-- コンテナ -->
  <div id="item1">1</div> <!-- アイテム -->
  <div id="item2">2</div> <!-- アイテム -->
  <div id="item3">3</div> <!-- アイテム -->
</div>
```

**ページ21（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  width: 500px;
  height: 300px;
}
```

**ページ22（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  grid-template-columns: 100px 50px;
  grid-template-rows: 100px 50px;
}
```

**ページ22（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  grid-template-columns: 50% 50%;
  grid-template-rows: 50% 50%;
}
```

**ページ33（フレキシブルレイアウト - フレックスボックスに関するプロパティ）**

```
#container {
  display: flex;
  width: 500px;
  height: 300px;
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| マルチデバイス対応 | PC・スマートフォン・タブレットなど様々なデバイスに対応し、最適な表示と操作性を提供する設計。 |
| レスポンシブデザイン | 同じURL・同じHTML/CSSを使用し、CSSメディアクエリで画面サイズ・解像度に合わせてレイアウトを動的に調整する手法。SEOに有利で管理しやすい。 |
| ダイナミックサービング | 同じURLのまま、サーバー側でデバイスの種類を検出してデバイスごとに異なるHTML/CSSを返す手法。 |
| セパレートURL | デスクトップ用（example.com）とモバイル用（m.example.com）など異なるURLを用意する手法。運用コストが高くなる。 |
| meta viewport | 画面上の仮想ウィンドウのサイズを指定するHTMLタグ。例: <meta name="viewport" content="width=device-width, initial-scale=1.0">。 |
| @media（メディアクエリ） | 画面幅（ブレイクポイント）などの条件に応じて異なるCSSスタイルを適用するためのルール。 |
| グリッドレイアウト（CSS Grid Layout） | 行（row）と列（column）の2次元で要素を配置するCSSレイアウトシステム。親要素に display: grid / inline-grid を指定する。 |
| grid-template-columns / grid-template-rows | グリッドコンテナ内の列（columns）および行（rows）の数と幅・高さを px や % などで指定するプロパティ。 |
| justify-items / align-items | グリッド内のアイテムを水平方向（justify-items）・垂直方向（align-items）に整列するプロパティ。値は start / end / center / stretch。 |
| ライン / トラック / セル / エリア | グリッドの構成要素。ラインは区切り線、トラックは行・列、セルは最小単位の1マス、エリアは1つ以上のセルの集まり。 |
| フレキシブルレイアウト（Flexbox） | 画面サイズやコンテナ幅に応じて要素のサイズ・配置を柔軟に変更するCSSレイアウトシステム。親要素に display: flex / inline-flex を指定する。 |
| 主軸（main axis）/ 交差軸（cross axis） | Flexboxにおいて、アイテムが配置される方向に走る軸が主軸、それに垂直に走る軸が交差軸。 |
| flex-direction | フレックスアイテムの配置方向を設定するプロパティ。row（デフォルト）/ row-reverse / column / column-reverse がある。 |
| flex-wrap | フレックスアイテムがコンテナ幅を超えたときに折り返すかを指定するプロパティ。nowrap（デフォルト）/ wrap / wrap-reverse がある。 |
| order / flex-grow / flex-shrink | フレックスアイテムに指定するプロパティ。orderは表示順序（デフォルト0）、flex-growは余白の拡張比率（デフォルト0）、flex-shrinkは縮小比率（デフォルト1）。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
