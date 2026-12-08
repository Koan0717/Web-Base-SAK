# 📘 HTML/CSS講座 基礎 / 2-5. セレクタの種類 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/02-05-selector-types.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第3回まとめ](../by-lesson/lesson-03.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] CSSの基本書式の理解
- [ ] セレクタの種類の把握
- [ ] classセレクタの指定方法

## 📌 単元要約

CSSのセレクタは、どのHTML要素にスタイルを適用するかを指定する仕組みです。基本となる「要素」「クラス（.）」「ID（#）」の使い分けに加え、全称セレクタ・属性セレクタ・子孫/子/隣接セレクタなどの結合子、さらに要素の状態に応じた「擬似クラス（:）」と要素の特定部分に適用する「擬似要素（::）」を学びます。

## 📝 要点サマリー

- セレクタがスタイルを適用する基本対象は「要素」「クラス」「ID」の3種類
- クラスセレクタは名前の前に「.」（ドット）を付け、複数要素に共通スタイルを適用できる
- IDセレクタは名前の前に「#」（シャープ）を付け、ページ内で一意に識別する要素に適用する
- 複数のセレクタはカンマ（,）で区切り、複数のプロパティと値はセミコロン（;）で区切る
- 子孫セレクタ（空白）、子セレクタ（>）、隣接セレクタ（+）で要素間の階層や位置関係を指定できる
- 擬似クラス（:hover, :focus, :first-child など）は要素の状態や条件に応じてスタイルを適用する
- 擬似要素（::before, ::after, ::first-line など）は要素の特定の部分にスタイルやコンテンツを適用する

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
