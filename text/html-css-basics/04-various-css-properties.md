# HTML/CSS講座 基礎 / 4. 様々なCSSプロパティ

- **教科書**: HTML/CSS講座 基礎
- **シラバス区分**: HTML/CSS基礎講座
- **対応回次**: 第3回
- **ページ数**: 74 ページ
- **取得日時**: 2026-12-08T08:26:39.893Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/html-css-basics/04-various-css-properties.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md)

## 📌 単元の概要

CSSで頻繁に使用するプロパティを「テキスト・フォント」「背景」「ボックス（サイズ・余白・境界線）」「配置（position・float・clear・display）」の4つのカテゴリに分けて体系的に学ぶ単元です。ボックスモデルの仕組みやショートハンド記述、各プロパティの値による表示の違いをコード例と実行結果を通じて理解できます。

## 📑 節一覧

1. **4-1. テキストとフォントに関するプロパティ**（p.1〜24 / 24枚）
2. **4-2. 背景に関するプロパティ**（p.25〜39 / 15枚）
3. **4-3. ボックスに関するプロパティ①**（p.40〜59 / 20枚）
4. **4-4. ボックスに関するプロパティ②**（p.60〜74 / 15枚）

---

## 4-1. テキストとフォントに関するプロパティ

### ページ 1：今回の内容

・代表的なテキストに関するプロパティ
・代表的なフォントに関するプロパティ

### ページ 2：テキストとフォントに関するプロパティ

【トピック】代表的なテキストに関するプロパティ（これから学習する項目）
・代表的なフォントに関するプロパティ

### ページ 3：テキストとフォントに関するプロパティ - 代表的なテキストに関するプロパティ

代表的なテキストに関するプロパティとして、以下の4つのプロパティを確認します。

① text-align
② line-height
③ text-indent
④ color

### ページ 4：テキストとフォントに関するプロパティ - text-align

① text-align
行の文字揃えを指定するプロパティです。
指定する値は、以下の通りです。

| 値 | 意味 |
|---|---|
| left | テキストを左揃えにします。（デフォルト） |
| right | テキストを右揃えにします。 |
| center | テキストを中央揃えにします。 |
| justify | テキストを両端揃えにします。 |
| start | LTRの言語では左揃え、RTLの言語では右揃えにします。 |
| end | LTRの言語では右揃え、RTLの言語では左揃えにします。 |

### ページ 5：テキストとフォントに関するプロパティ - text-alignプロパティの使用例

■ text-alignプロパティの使用例（text-align.html）
.left-align、.right-align、.center-align クラスにそれぞれ left / right / center を指定したHTMLの例。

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

### ページ 6：テキストとフォントに関するプロパティ - text-align 実行結果

[図解] ブラウザ実行結果のスクリーンショット。1行目が左端、2行目が右端、3行目が中央に揃って表示されている。

「text-align: left;」は、テキストを左端に揃えます。これは通常のデフォルト設定です。
「text-align: right;」テキストを右端に揃えます。
「text-align: center;」テキストを中央に揃えます。見出しや強調したいテキストに使われます。

### ページ 7：テキストとフォントに関するプロパティ - line-height / text-indent

② line-height: 行の高さを指定するプロパティです。
| 値 | 意味 |
|---|---|
| 数値 | フォントサイズに対する倍率で行の高さを指定 |
| 長さ | px・pt・emなどの単位で行の高さを指定 |
| パーセント | 親要素のフォントサイズに対する割合で行の高さを指定 |
| normal | ブラウザのデフォルトの行の高さを使用 |

③ text-indent: 段落をインデントするプロパティです。
| 値 | 意味 |
|---|---|
| 長さ | px・pt・emなどの単位でインデントを指定 |
| パーセント | 親要素の幅に対する割合でインデントを指定 |
| 負の値 | インデントを逆方向に指定できます。 |

### ページ 8：テキストとフォントに関するプロパティ - line-heightとtext-indentの使用例

■ line-heightプロパティとtext-indentプロパティの使用例（line-height_text-indent.html）
.styled-text クラスに line-height: 1.8; text-indent: 2em; を指定した例。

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

### ページ 9：テキストとフォントに関するプロパティ - line-heightとtext-indent 実行結果

[図解] ブラウザ実行結果。1行目だけが2文字分（2em）字下げされ、行間が1.8倍に広がって表示されている。

line-heightプロパティは、テキストの行の高さを指定します。
行の高さは通常、フォントサイズを基準に相対的に指定されます。今回はline-heightを1.8に設定しているため、行の高さが通常の1.8倍になります。
text-indentプロパティは、段落の最初の行のインデントを指定します。
2emは、フォントサイズの2倍のスペースを意味します。

### ページ 10：テキストとフォントに関するプロパティ - color

④ color
色を指定するプロパティです。様々な方法で色を指定することができます。

1. キーワードによる指定
140以上の色の名前（キーワード）が定義されており、それを使って色を指定することができます。

2. 16進数カラーコード（Hex）による指定
16進数のカラーコード（#RRGGBB形式）を使用して色を指定します。

3. 関数による指定
rgb()、rgba()、hsl()、hsla() 関数を使用して色や透明度を指定します。

```
p {color: red;/* 赤 */ background-color: blue; /* 青 */ }
```

```
h1 {color: #ff0000; /* 赤 */ background-color: #00ff00; /* 緑 */}
```

```
h1{color: rgb(255, 0, 0); /* 赤 */}
h2{background-color: rgba(0, 0, 255, 0.5); /* 半透明の青 */}
h3{color: hsl(240, 100%, 50%); /* 青 */}
h4{background-color: hsla(120, 100%, 50%, 0.3); /* 半透明の緑 */}
```

### ページ 11：テキストとフォントに関するプロパティ - colorプロパティの使用例

■ colorプロパティの使用例（color.html）
キーワード（blue）、16進数（#4CAF50）、rgb関数（rgb(255, 165, 0)）で文字色を指定する例。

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

### ページ 12：テキストとフォントに関するプロパティ - color 実行結果

[図解] ブラウザ実行結果。3つの段落が青色・緑色・オレンジ色で表示されている。

3つの段落がそれぞれ異なる色で表示されます。
最初の段落は青色 (blue)
2番目の段落はカスタムの緑色 (#4CAF50)
3番目の段落はオレンジ色 (rgb(255, 165, 0))
色の指定に、キーワード（blue）16進数（#4CAF50）関数（rgb(255, 165, 0)）を使用しています。

### ページ 13：テキストとフォントに関するプロパティ - その他のテキストに関するプロパティ

■ その他のテキストに関するプロパティ

| プロパティ・値 | 意味 |
|---|---|
| letter-spacing | 文字の間隔を指定する |
| word-spacing | 単語と単語の間隔を指定する |
| writing-mode: vertical-rl; | 文字を縦書きにする |
| line-break | 改行のルールを指定する |
| word-break: keep-all; | 文章の途中で改行を抑制する |
| text-decoration-line | 文字に線を引く |
| text-decoration | 文字に対する線の設定をまとめる |
| text-transform | アルファベット表記を大文字や小文字に統一する |
| text-overflow: ellipsis; | 表示がはみ出る文字を省略する |

### ページ 14：テキストとフォントに関するプロパティ

・代表的なテキストに関するプロパティ
【トピック】代表的なフォントに関するプロパティ（これから学習する項目）

### ページ 15：テキストとフォントに関するプロパティ - 代表的なフォントに関するプロパティ

フォントは、文字のデザインやスタイルを表現するためのデジタルデータです。
フォントは、印刷物やデジタル媒体でテキストを表示する際に使われ、文字の形状・太さ・傾斜などの視覚的な特性を決定します。

WindowsとMacOSでは、標準フォントが異なります。
Windowsの標準フォントは、①Arial ②Times New Roman ③Calibri ④Segoe UIなどが挙げられます。
Macの標準フォントは、①Helvetica Neue ②San Francisco ③Timesなどが挙げられます。

代表的なフォントに関するプロパティとして、以下の5つのプロパティを確認します。
① font-style
② font-weight
③ font-size
④ font-family
⑤ font

### ページ 16：テキストとフォントに関するプロパティ - font-style / font-weight

① font-style
使用するフォントのスタイルを指定するプロパティです。
| 値 | 意味 |
|---|---|
| normal | 通常のスタイル（デフォルト） |
| italic | 斜体 |
| oblique | 傾斜 |

② font-weight
フォントの太さを指定するプロパティです。
| 値 | 意味 |
|---|---|
| normal | 通常の太さ |
| bold | 太字 |
| 数値 | 通常、400がnormal、700がboldに相当します。 |

### ページ 17：テキストとフォントに関するプロパティ - font-styleとfont-weightの使用例

■ font-styleプロパティとfont-weightの使用例（font-style_font-weight.html）
italic + bold と oblique + 500 を指定する例。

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

### ページ 18：テキストとフォントに関するプロパティ - font-styleとfont-weight 実行結果

[図解] ブラウザ実行結果。1行目は斜体かつ太字、2行目は傾斜体で太さ500で表示されている。

italic は、フォントデザイナーが意図した正式な斜体であるため、特に印刷物やプロフェッショナルな文書でよく使用されます。
oblique は、コンピュータで文字を斜めにした簡易的なスタイルであり、italic が利用できない場合の代替として使用されることが多いです。

フォントの太さはbold（700）と500を指定しています。
デザイン要件に応じてフォントを調整する際に役立つスタイルの設定方法です。

### ページ 19：テキストとフォントに関するプロパティ - font-size / font-family

③ font-size
フォントのサイズを指定するプロパティです。
| 値 | 意味 |
|---|---|
| 絶対値 | xx-small・x-small・small・medium・large・x-large・xx-largeの指定が可能 |
| パーセント | 親要素との比率で指定が可能 |
| 単位付きの値 | px・em・rem・ptでの指定が可能 |

④ font-family
テキストに使用するフォントの種類（フォントファミリー）を詳細に指定します。
複数のフォントをカンマで区切ってリストすることで、優先順を設定できます。
| 値 | 意味 |
|---|---|
| フォント名 | Arial・Times New Romanなど具体的にフォントを指定できます。 |

### ページ 20：テキストとフォントに関するプロパティ - font-sizeとfont-familyの使用例

■ font-sizeプロパティとfont-familyプロパティの使用例（font-size_font-family.html）
font-size: 24px と font-family: "Times New Roman", Times, serif を指定する例。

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

### ページ 21：テキストとフォントに関するプロパティ - font-sizeとfont-family 実行結果

[図解] ブラウザ実行結果。1行目が24pxの大きな文字、2行目がセリフフォントで表示されている。

1つ目のp要素（large-textクラス）では、font-size: 24px;が指定されています。
2つ目のp要素（serif-fontクラス）では、font-family: "Times New Roman", Times, serifが指定されています。Times New Romanが利用できない場合、次のTimesが使用され、それも利用できない場合serifフォントが使われます。

### ページ 22：テキストとフォントに関するプロパティ - font（ショートハンド）

⑤ font
フォント関連プロパティ（font-style・font-weight・font-size・line-height・font-family）を一度に設定するショートハンドプロパティです。

■ fontプロパティの使用例（font.html）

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

### ページ 23：テキストとフォントに関するプロパティ - font 実行結果

[図解] ブラウザ実行結果。斜体・太字・16px/行高1.5・Arial/sans-serifで表示されている。

fontプロパティの様に、複数のフォントスタイル関連プロパティを一行で指定できるプロパティをショートハンド（短縮）プロパティと言います。
今回は、以下の5つの項目を指定しています。
①斜体（italic）で表示
②文字を太字（bold）で表示します。
③文字サイズを16ピクセル（16px）に設定。
④行の高さを文字サイズの1.5倍に設定。
⑤フォントファミリーをArialに指定し、利用できない場合はsans-serifフォントを指定。

### ページ 24：今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・テキストに関するプロパティとしては、行の文字揃えを指定するtext-align・行の高さを指定するline-height・段落をインデントするtext-indent・テキストの色を指定するcolorなどが挙げられます。
・フォントに関するプロパティとしては、使用するフォントを指定するfont-style・フォントの太さを指定するfont-weight・フォントのサイズを指定するfont-size・使用するフォントを詳細に指定するfont-family・フォントに関する設定をまとめて指定するfontなどが挙げられます。

## 4-2. 背景に関するプロパティ

### ページ 25：今回の内容

・代表的な背景に関するプロパティ

### ページ 26：背景に関するプロパティ - 代表的な背景に関するプロパティ

代表的な背景に関するプロパティとして、以下のプロパティを確認します。

① background-color
② background-image
③ background-size（スライド表記: backgroud-size）
④ background-repeat
⑤ background-position
⑥ background

### ページ 27：背景に関するプロパティ - background-color

① background-colorプロパティ
背景色を指定するプロパティです。キーワード・16進数・関数による色の指定が可能です。（background-color.html）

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

### ページ 28：背景に関するプロパティ - background-color 実行結果

[図解] ブラウザ実行結果。1つ目の段落は黄色の背景、2つ目の段落は明るい青色の背景で表示されている。

このHTMLページをブラウザで開くと、2つの段落がそれぞれ異なる背景色で表示されます。
最初の段落は黄色 (yellow)
2番目の段落は明るい青色 (#ADD8E6)

colorプロパティと同じく、background-colorプロパティもキーワード・16進数・関数による色の指定が可能です。

### ページ 29：背景に関するプロパティ - background-image

② background-imageプロパティ
背景画像を指定するプロパティです。urlで画像のパスを指定します。（background-image.html）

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

### ページ 30：背景に関するプロパティ - background-image 実行結果

[図解] ブラウザ実行結果。divの1行分の高さの中に背景画像の一部だけが見切れて表示され、前面に白文字で「背景画像が表示できます。」と表示されている。

背景に画像を表示しています。
background-imageプロパティは背景画像の設定ですので、前面に文字表示できます。

しかし、この例では画像がdivの範囲内での表示となり見切れてしまっています。
解決するには、次に確認するbackground-sizeプロパティやwidth・heightプロパティの指定が必要です。

### ページ 31：背景に関するプロパティ - background-size (auto)

③ background-sizeプロパティ
背景画像のサイズを指定するプロパティです。

| 値 | 意味 |
|---|---|
| auto | サイズを自動算出します。基本は元画像のサイズです。（デフォルト） |
| cover | 要素全体を背景画像でカバーします。 |
| contain | 背景画像が要素の領域全体に収まるようにサイズを指定。 |

autoの場合:
[図解] 1000px×1000pxの領域に、元画像（640px×500px）が元のサイズで敷き詰められて繰り返し表示されている。

```
.image {
  background-image: url('画像のパス');
  background-size: auto;
  height: 1000px;
  width: 1000px;
}
```

### ページ 32：背景に関するプロパティ - background-size (cover / contain)

・coverの場合
[図解] 1000px×1000pxの領域全体を1枚の背景画像が隙間なく覆うように拡大表示されている（はみ出た部分は切り取られる）。

・containの場合
[図解] 1000px×1000pxの領域に画像全体が収まるように拡大表示され、余った下部スペースに画像が繰り返されている。

```
.image {
  background-image: url('画像のパス');
  background-size: cover;
  height: 1000px; width: 1000px;
}
```

```
.image {
  background-image: url('画像のパス');
  background-size: contain;
  height: 1000px; width: 1000px;
}
```

### ページ 33：背景に関するプロパティ - background-position

④ background-positionプロパティ
背景画像の位置を指定するプロパティです。

| 値 | 意味 |
|---|---|
| top・center・bottom | 垂直位置を指定します。 |
| left・center・right | 水平位置を指定します。 |
| px | 具体的なピクセル値で位置を指定。 |
| % | 要素のサイズに対する割合で位置を指定。 |

[図解] 左図にキーワードによる9箇所の配置（top left / top center / top right / center left / center center / center right / bottom left / bottom center / bottom right）、右図に左から50%・上から60%の位置指定の例を示している。

### ページ 34：背景に関するプロパティ - background-repeat (repeat)

⑤ background-repeatプロパティ
背景画像の繰り返しを指定するプロパティです。

| 値 | 意味 |
|---|---|
| repeat | 背景画像を水平方向と垂直方向の両方に繰り返します。 |
| repeat-x | 背景画像を水平方向（X軸）にのみ繰り返します。 |
| repeat-y | 背景画像を垂直方向（Y軸）にのみ繰り返します。 |
| no-repeat | 背景画像を繰り返しません。1回のみ表示されます。 |

repeatの指定:
[図解] 1000px×1000pxの領域に、640px×500pxの画像が水平・垂直の両方向に繰り返されている。

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat;
  height: 1000px;
  width: 1000px;
}
```

### ページ 35：背景に関するプロパティ - background-repeat (repeat-x / repeat-y)

・repeat-xの指定
[図解] 1000px×1000pxの領域で、水平方向（横方向）にのみ画像が繰り返されている。

・repeat-yの指定
[図解] 1000px×1000pxの領域で、垂直方向（縦方向）にのみ画像が繰り返されている。

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat-x;
  height: 1000px; width: 1000px;
}
```

```
.image {
  background-image: url('画像のパス');
  background-repeat: repeat-y;
  height: 1000px; width: 1000px;
}
```

### ページ 36：背景に関するプロパティ - background（ショートハンド）

⑤ backgroundプロパティ
背景の設定をまとめて設定するプロパティです。
以下の内容は、backgroundプロパティ1つでまとめて指定可能です。

・background-color: 背景色を指定
・background-image: 背景画像を指定
・background-repeat: 背景画像の繰り返し方法を指定
・background-attachment: 背景画像のスクロールに対する挙動を指定
・background-position: 背景画像の開始位置を指定
・background-size: 背景画像のサイズを指定
・background-origin: 背景画像の基準位置（境界ボックス）を指定
・background-clip: 背景画像の表示範囲を指定

### ページ 37：背景に関するプロパティ - backgroundプロパティの使用例

backgroundプロパティのショートハンド使用例（background.html）。画像パス、no-repeat、center center / cover を1行で指定している。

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

### ページ 38：背景に関するプロパティ - background 実行結果

[図解] ブラウザ実行結果。1000px×1000pxの正方形領域に背景画像が中央揃え・繰り返しなし・coverで綺麗に収まって表示されている。

backgroundプロパティを用いて、以下の内容をまとめて指定しています。
・background-image: url('./common/images/example.jpg') - 背景画像を指定。
・background-repeat: no-repeat - 背景画像を繰り返さない。
・background-position: center center - 背景画像を中央に配置。
・background-size: cover - 背景画像をコンテナ全体にカバーさせる。

### ページ 39：今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・背景に関するプロパティとしては、背景色を表示するbackground-color・背景画像を表示するbackground-image・背景画像サイズを指定するbackground-size・背景画像を繰り返し指定するbackground-repeat・背景画像を表示する位置を指定するbackground-position・背景の設定をまとめて設定するbackgroundなどが挙げられます。

## 4-3. ボックスに関するプロパティ①

### ページ 40：今回の内容

・サイズに関するプロパティ
・余白に関するプロパティ
・境界線に関するプロパティ

### ページ 41：ボックスに関するプロパティ①

【トピック】サイズに関するプロパティ（これから学習する項目）
・余白に関するプロパティ
・境界線に関するプロパティ

### ページ 42：ボックスに関するプロパティ① - ボックスモデル

ボックスモデルは、HTMLとCSSで要素のレイアウトを管理するための基本的な概念です。
Webページの各要素（テキストや画像など）は、矩形の「ボックス」として扱い、このボックスがページ上でどのように配置されるかを決定します。

■ ボックスモデルの構成要素
① コンテンツ
領域メインコンテンツを表示する部分です。widthプロパティとheightプロパティで設定します。
② パディング
コンテンツ領域とボーダーの間にある余白部分です。paddingプロパティで設定します。
③ ボーダー
パディングとマージンの間にある境界線です。borderプロパティで設定します。
④ マージン
ボーダーと他の要素やページ端との間の外側の余白部分です。marginプロパティで設定します。

### ページ 43：ボックスに関するプロパティ① - ボックスモデルの図解

[図解] 内側から「コンテンツ領域（width / height）」→「パディング領域（padding）」→「ボーダー領域（border）」→「マージン領域（margin）」の4層構造を示すボックスモデル図。

ボックスモデルは、HTML要素のレイアウトとサイズを管理するための基本的な概念です。
CSSを使ったスタイリングで特に重要です。詳しくはCSSの章で学習します。

### ページ 44：ボックスに関するプロパティ① - サイズに関するプロパティ一覧

代表的なサイズに関するプロパティとして、以下のプロパティを確認します。

① width
② height
③ max-width
④ max-height
⑤ min-width
⑥ min-height
⑦ box-sizing（スライド表記: box-sizng）

### ページ 45：ボックスに関するプロパティ① - width / height

① width: コンテンツ領域の幅を指定するプロパティです。
② height: コンテンツ領域の高さを指定するプロパティです。

[図解] ボックスモデル内のコンテンツ領域の横幅が width、縦の高さが height であることを示す図。

CHECK:
width・heightの値は「固定サイズ指定」の場合は、絶対単位による指定が適しています。
「レスポンシブデザイン」や「親要素依存のサイズ指定」は、相対単位による指定が適します。

### ページ 46：ボックスに関するプロパティ① - max-width / max-height

③ max-width: コンテンツ領域の最大の幅を指定するプロパティです。
④ max-height: コンテンツ領域の最大の高さを指定するプロパティです。

[図解] PC・スマートフォンで width:80%, height:80% を指定するとPCでは大きすぎるが、max-width:500px, max-height:500px を指定することで最大サイズを500pxに制限できる様子を示している。

PC・スマートフォンにおいて、画面の親要素に対して「width:80% height:80%」を指定した場合、コンテンツの大きさが、スマートフォンではちょうどいいがPCでは大きすぎるとします。
この時、max-widthとmax-heightを指定すると、コンテンツ領域の最大サイズを制限できます。

### ページ 47：ボックスに関するプロパティ① - min-width / min-height

⑤ min-width: コンテンツ領域の最小の幅を指定するプロパティです。
⑥ min-height: コンテンツ領域の最小の高さを指定するプロパティです。

[図解] PC・スマートフォンで width:20%, height:20% を指定するとスマホでは小さすぎるが、min-width:500px, min-height:500px を指定することで最小サイズを500px以上に保てる様子を示している。

PC・スマートフォンにおいて、画面の親要素に対して「width:20% height:20%」を指定した場合、コンテンツの大きさが、PCではちょうどいいがスマートフォンでは小さすぎるとします。
この時、min-widthとmin-heightを指定すると、コンテンツ領域の最小サイズを制限できます。

### ページ 48：ボックスに関するプロパティ① - box-sizing

⑦ box-sizing
ボックスの幅 (width) と高さ (height) に、どの領域までを含めるかを指定するプロパティです。

| 値 | 意味 |
|---|---|
| content-box | widthとheightは、コンテンツ領域のサイズを指定します。（デフォルト） |
| border-box | widthとheightは、パディングとボーダーを含む領域のサイズを指定します。 |
| inherit | 親要素の box-sizing プロパティの値を継承します。 |

[図解] content-box ではコンテンツ領域のみが width / height の対象となり、border-box ではコンテンツ＋パディング＋ボーダーまでが width / height の対象となることを示すボックスモデル図。

### ページ 49：ボックスに関するプロパティ①

・サイズに関するプロパティ
【トピック】余白に関するプロパティ（これから学習する項目）
・境界線に関するプロパティ

### ページ 50：ボックスに関するプロパティ① - 余白に関するプロパティ一覧

代表的な余白に関するプロパティとして、以下の2つのプロパティを確認します。

① margin
② padding

### ページ 51：ボックスに関するプロパティ① - margin / padding

① margin: ボックスの外側（ボーダー領域の外側）にスペースを作るプロパティです。
② padding: ボックスの内側（ボーダー領域の内側）にスペースを作るプロパティです。

[図解] ボーダー領域の外側が margin（マージン領域）、内側（コンテンツ領域との間）が padding（パディング領域）であることを示す図。

CHECK:
box-sizing: content-box; では、paddingはボックスの幅(width)や高さ(height)に含まれません。
box-sizing: border-box; を指定すると、paddingはボックスの幅や高さに含まれます。

### ページ 52：ボックスに関するプロパティ① - margin・paddingの使用例 (HTML)

■ margin・paddingの使用例（margin_padding.html）
.m1, .m4, .p1, .p4, .m1 .p1 をそれぞれ .out で囲んで比較するHTML例。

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

### ページ 53：ボックスに関するプロパティ① - margin・paddingの使用例 (CSS)

margin_padding.css の定義と解説:
・.m1: すべての方向に10pxの余白を設定します。
・.m4: 上10px、右20px、下30px、左40pxの余白を設定します。
・.p1: すべての方向に10pxの内側余白を設定します。
・.p4: 上10px、右20px、下30px、左40pxの内側余白を設定します。
・.out: 下に10pxの余白、背景をライトブルーに設定します。

```
.m1{ width:100px; height:100px; background-color: orange; margin:10px}
.m4{ width:100px; height:100px; background-color:orange; margin:10px 20px 30px 40px}
.p1{ width:100px; height:100px; background-color:orange; padding:10px}
.p4{ width:100px; height:100px; background-color:orange; padding:10px 20px 30px 40px}
.out{ background-color:lightblue; margin-bottom:10px;}
```

### ページ 54：ボックスに関するプロパティ① - margin・padding 実行結果

[図解] ブラウザ実行結果。ライトブルーの親要素(.out)の中で、オレンジ色のボックス(.m1, .m4, .p1, .p4, .m1 .p1)がそれぞれのmargin（外側余白による位置ずれ）とpadding（内側余白によるオレンジ領域の拡大）の違いで表示されている。

### ページ 55：ボックスに関するプロパティ①

・サイズに関するプロパティ
・余白に関するプロパティ
【トピック】境界線に関するプロパティ（これから学習する項目）

### ページ 56：ボックスに関するプロパティ① - border (HTML)

① border
境界線（ボーダー）の枠の太さ・スタイル・色を指定するプロパティです。

■ borderの使用例（border.html）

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

### ページ 57：ボックスに関するプロパティ① - border (CSS)

border.css の定義と解説:
・.border: 全体に2pxの黒い実線の枠を設定し、外側に20px、内側に10pxの余白を追加します。
・.border-top: 上部のみ4pxの破線（赤オレンジ）を設定します。
・.border-bottom: 下部のみ3pxの二重線（青）を設定します。
・.border-left: 左側のみ5pxの点線（緑）を設定します。
・.border-right: 右側のみ6pxの溝状の線（黄色）を設定します。
・.border-rounded: 全体に2pxの実線（グレー）を設定し、角を10pxの丸みで囲みます。

```
.border {margin: 20px;padding: 10px;border: 2px solid #333; }
.border-top {border-top: 4px dashed #ff5733; }
.border-bottom {border-bottom: 3px double #007bff; }
.border-left {border-left: 5px dotted #28a745; }
.border-right {border-right: 6px groove #ffc107; }
.border-rounded {border: 2px solid #6c757d;border-radius: 10px; }
```

### ページ 58：ボックスに関するプロパティ① - border 実行結果

[図解] ブラウザ実行結果。上から順に、上部4px破線(dashed)、下部3px二重線(double)、左側5px点線(dotted)、右側6px溝線(groove)、角丸2px実線(border-radius)の5つのボックスが表示されている。

### ページ 59：今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・width/heightは、コンテンツ領域の幅と高さを指定するプロパティです。
・max-width/max-heightは、コンテンツ領域の最大の幅と高さを指定するプロパティです。
・min-width/min-heightは、コンテンツ領域の最小の幅と高さを指定するプロパティです。
・box-sizingは、幅(width)と高さ(height)に、どの領域まで含めるかを指定するプロパティです。
・margin/paddingは、ボックスの内側と外側の余白を指定するプロパティです。
・borderは、境界線（ボーダー）の枠の太さ・スタイル・色を指定するプロパティです。

## 4-4. ボックスに関するプロパティ②

### ページ 60：今回の内容

・配置に関するプロパティ

### ページ 61：ボックスに関するプロパティ②

【トピック】配置に関するプロパティ（これから学習する項目）

### ページ 62：ボックスに関するプロパティ② - 配置に関するプロパティ一覧

ボックスの配置に関するプロパティとして、以下のプロパティを確認します。

① position
② float
③ clear
④ display

### ページ 63：ボックスに関するプロパティ② - position

① position
ボックスの位置を指定するプロパティです。positionプロパティでは、以下の値を指定します。

| 値 | 意味 |
|---|---|
| static | ボックスを通常の文書の流れに従って配置します。top・right・bottom・leftプロパティは無効です。 |
| relative | ボックスを本来の表示位置を基準に、相対的に移動し配置します。位置の移動には、top・right・bottom・leftプロパティを使用します。 |
| absolute | ボックスを最も近い親要素（positionがrelative・absolute・fixedのいずれかに設定されている）を基準に、相対的に移動し配置します。位置の移動には、top・right・bottom・leftプロパティを使用します。 |
| fixed | ボックスをビューポート（表示領域）を基準に、相対的に移動し配置します。位置の移動には、top・right・bottom・leftプロパティを使用します。 |

CHECK:
positionプロパティでrelative・absolute・fixedが設定されている場合、top・right・bottom・leftプロパティを使用してボックスの位置を調整できます。

### ページ 64：ボックスに関するプロパティ② - positionの4値の図解

[図解] position の4つの値（static / relative / absolute / fixed）の動作比較図。
・static: 標準位置に配置され、top・right・bottom・leftは無効。
・relative: 本来の標準位置を基準に上下左右へ移動。
・absolute: 親要素を基準に上下左右へ移動。
・fixed: 表示領域（ビューポート）を基準に配置され、スクロールしても位置が固定される。

### ページ 65：ボックスに関するプロパティ② - positionプロパティの使用例 (HTML)

■ positionプロパティの使用例（position.html）
default-box, relative-box, absolute-box, fixed-box の4つのdivを配置したHTML例。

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

### ページ 66：ボックスに関するプロパティ② - positionプロパティの使用例 (CSS)

position.css の定義。static、relative（top:10px, left:20px）、absolute（top:50px, right:10px）、fixed（bottom:0, left:0）を指定している。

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

### ページ 67：ボックスに関するプロパティ② - position 実行結果

[図解] ブラウザ実行結果。default-boxが左上に通常配置され、relative-boxが少し右下へずれ、absolute-boxが右端から10px・上から50pxの位置、fixed-boxが画面左下端に固定表示されている。

### ページ 68：ボックスに関するプロパティ② - float

② float
ボックスを浮かせて、他の要素がその周りに回り込むようにするプロパティです。
主にテキストや画像を左右に並べるために使用されます。

[図解] 通常は画像の下にテキストが縦並びになるが、画像に float: left を指定するとテキストが画像の右側から下側へ回り込む様子を示している。

例えば、画像（ブロック要素）とテキスト（インライン要素）を指定しているとします。
この時、テキストは画像と縦並びに配置されます。
画像に対しfloatプロパティを指定すると、画像を浮動させ配置することができます。
これにより、テキストは浮動した画像の周りに回り込むようになります。

### ページ 69：ボックスに関するプロパティ② - clear

③ clear
floatの影響を受けないように、要素の前後の回り込みを解除するプロパティです。

[図解] 画像に float: left を指定すると後続要素が回り込むが、回り込みをクリアしたい要素に clear を指定することで画像の下の新しい行から配置される様子を示している。

floatプロパティによりボックスを浮動させると、他の要素はその横に表示されることを確認しました。
要素の回りこみを止めたい場合は、clearプロパティによって回りこみをクリアする必要があります。

### ページ 70：ボックスに関するプロパティ② - display

④ display
ボックスの表示方法や配置に関する挙動を定義するプロパティです。

| 値 | 意味 |
|---|---|
| inline | ボックスをインライン要素として表示します。幅はコンテンツに応じて決まり、他の要素と同じ行に配置されます。 |
| block | ボックスをブロックレベル要素として表示します。幅は親要素の全幅を占め、他の要素とは別の行に配置されます。 |
| inline-block | ボックスをインライン要素のように同じ行に配置しますが、ブロック要素のように幅や高さを指定できます。 |
| none | 要素を表示しません。 |
| flex | ボックスをフレックスコンテナとして表示します。 |
| grid | ボックスをグリッドコンテナとして表示します。 |
| inline-flex | ボックスをインライン要素として表示されるフレックスコンテナとします。 |
| inline-grid | ボックスをインライン要素として表示されるグリッドコンテナとします。 |

### ページ 71：ボックスに関するプロパティ② - displayプロパティの使用例 (HTML)

■ displayプロパティの使用例（display.html）
block-box, inline-box, inline-block-box, none-box の表示の違いを確認するHTML例。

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

### ページ 72：ボックスに関するプロパティ② - displayプロパティの使用例 (CSS)

display.css の定義。block, inline, inline-block, none, flex をそれぞれ設定している。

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

### ページ 73：ボックスに関するプロパティ② - display 実行結果

[図解] ブラウザ実行結果。1行目に水色のブロック要素が全幅で表示され、2行目に黄緑のインライン要素1・2とピンクのインラインブロック要素が横並びで表示されている。none-boxは非表示。

.block-boxは、display: blockで指定され、幅全体を占有し改行されます。
.inline-boxは、display: inlineで横に並び、幅は内容に応じて決定されます。
.inline-block-boxは、display: inline-blockで横に並びつつ、ブロック要素のように幅や高さを指定できます。
.none-boxは、display: noneで完全に非表示となり、文書フローにも影響を与えません。
それぞれの表示方法に応じたレイアウトの違いが確認できます。

### ページ 74：今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・positionは、ボックスの位置を指定するプロパティです。
・positionのrelativeやabsoluteでは、本来の位置や親要素を基準に相対的にボックス位置を指定します。
・floatは、ボックスを浮かせて、他の要素がその周りに回り込むようにするプロパティです。
・clearは、floatの影響を受けないように、要素の前後の回り込みを解除するプロパティです。
・displayは、ボックスの種類を指定・制御するプロパティです。
・displayのblockとinlineの違いを理解することで、要素の表示方法を適切に制御できます。

