# 📘 HTML/CSS講座 基礎 / 4. 様々なCSSプロパティ 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/04-various-css-properties.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第3回まとめ](../by-lesson/lesson-03.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] CSSの基本書式の理解
- [ ] セレクタの種類の把握
- [ ] classセレクタの指定方法

## 📌 単元要約

CSSで頻繁に使用するプロパティを「テキスト・フォント」「背景」「ボックス（サイズ・余白・境界線）」「配置（position・float・clear・display）」の4つのカテゴリに分けて体系的に学ぶ単元です。ボックスモデルの仕組みやショートハンド記述、各プロパティの値による表示の違いをコード例と実行結果を通じて理解できます。

## 📝 要点サマリー

- テキスト関連：text-align（文字揃え）、line-height（行高）、text-indent（段落1行目の字下げ）、color（キーワード・Hex・rgb/rgba/hsl/hsla）
- フォント関連：font-style（italicとobliqueの違い）、font-weight（400=normal, 700=bold）、font-size、font-family（優先順）、ショートハンドの font
- 背景関連：background-color、background-image、background-size（auto/cover/contain）、background-position、background-repeat、ショートハンドの background
- ボックスモデルは内側から「コンテンツ → パディング → ボーダー → マージン」の4層構造で構成される
- box-sizing: content-box（デフォルト）はコンテンツ領域のみ、border-box はパディングとボーダーまでを width/height に含める
- max-width/max-height や min-width/min-height でレスポンシブ時の最大・最小サイズを制限できる
- margin（外側余白）・padding（内側余白）は4値指定で「上・右・下・左」の時計回りに指定する
- position の4値（static / relative / absolute / fixed）の基準位置の違いと、float / clear による回り込み制御
- display の block / inline / inline-block / none の違いと文書フローへの影響

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
