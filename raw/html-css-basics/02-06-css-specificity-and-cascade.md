# 2-6. CSSの優先度とカスケード

## スライド 1: 今回の内容
- カスケードとは
- CSSの継承

## スライド 2: CSSのカスケードと継承 - カスケードとは
章扉：カスケードとは（本セクションのトピック）
- **カスケードとは**（現在位置）
- CSSの継承

## スライド 3: カスケードとは
CSSの**カスケード**は、複数のCSSルールが競合する場合に、どのスタイルが適用されるかを決定するルールです。
カスケードは、以下の3つの要素が関与します。

1. **`!important`**
   `!important` が付けられたスタイルは、他のどのスタイルより優先されます。
2. **セレクタの詳細度**
   セレクタが詳細で具体的であるほど、そのセレクタによるスタイルの優先度は高くなります。
3. **読み込み順**
   同じ詳細度のセレクタが複数ある場合、後から読み込まれたスタイルシートや、スタイルシート内で後に記述されたスタイルが優先されます。

## スライド 4: カスケードとは（!importantによるスタイルの優先）
### `!important`によるスタイルの優先
`!important` が付けられたスタイルは、他のどのスタイルより優先されます。

```html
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

## スライド 5: カスケードとは（!importantの実行結果）
### 実行結果
[図解] ブラウザで `important.html` を開いた画面。「この段落は、exampleクラスです。」が赤文字で表示されている。

`.example { color: red !important; }`には、`!important` が付いています。
したがって、`.example {color: blue;}`よりも`.example { color: red !important; }`が優先され、example要素は赤色になります。

## スライド 6: カスケードとは（セレクタの詳細度）
### セレクタの詳細度
セレクタが詳細で具体的であるほど、そのセレクタによるスタイルの優先度は高くなります。

詳細度は、以下の4つの要素によって、`(a,b,c,d)`の4つの数値で表されます。
- **a.** インラインスタイルの数 (`style="color: red;"`)
- **b.** IDセレクタの数 (`#header`)
- **c.** クラスセレクタ・属性セレクタ・擬似クラスの数 (`.menu`, `[type="text"]`, `:hover`)
- **d.** タグセレクタ、擬似要素の数 (`p`, `::before`)

詳細度がより高いセレクタのスタイルが優先されます。
例えば、`#header`（IDセレクタ）1つのセレクタと`.menu`（クラスセレクタ）1つのセレクタでは、前者の詳細度は`(0,1,0,0)`・後者の詳細度は`(0,0,1,0)`となり、前者が優先されます。

## スライド 7: カスケードとは（セレクタの詳細度によるスタイルの優先）
### セレクタの詳細度によるスタイルの優先

```html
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

## スライド 8: カスケードとは（セレクタの詳細度の実行結果）
### 実行結果
[図解] ブラウザで `specificity.html` を開いた画面。「この段落は、exampleクラスです。」がオレンジ色で表示されている。

スタイルの優先順序は以下の通りです。
1. `p#example { color: orange; }` 詳細度 `0,1,0,1` で最優先。
2. `#example { color: green; }` 詳細度 `0,1,0,0`
3. `p.example { color: orange; }` 詳細度 `0,0,1,1`
4. `.example { color: blue; }` 詳細度 `0,0,1,0`

結論として、`<p class="example" id="example">` 要素の文字色は `orange` になります。

## スライド 9: カスケードとは（読み込み順）
### 読み込み順
同じ詳細度のセレクタが複数ある場合、後から読み込まれたスタイルシートや、スタイルシート内で後に記述されたスタイルが優先されます。

```html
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

## スライド 10: カスケードとは（読み込み順の実行結果）
### 実行結果
[図解] ブラウザで `cascadeorder.html` を開いた画面。「この段落は、exampleクラスです。」が青文字で表示されている。

CSSは同じ詳細度のルールが複数ある場合、後に読み込まれたスタイルが優先されます。
したがって、`.example {color: blue;}`が優先され、example要素は青色になります。

## スライド 11: CSSのカスケードと継承 - CSSの継承
章扉：CSSの継承（本セクションのトピック）
- カスケードとは
- **CSSの継承**（現在位置）

## スライド 12: 継承とは
CSSの**継承**とは、親要素のスタイルがその子要素に引き継がれるプロセスです。
大半のプロパティは継承されますが継承されないプロパティ（`margin`・`padding`・`border`など）もあります。

[図解] 継承の流れ：
1. `* { font-size: 20px; }` → 「20pxの文字」
2. ↓ `body { text-align: center; border:solid; }` → 「20pxの文字」「文字を中央に指定」
3. ↓ `p { color: red; }` → 「20pxの文字」「文字を中央に指定」「文字を赤に指定」（※ `border:solid;` は継承されない。）

```css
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

## スライド 13: 継承とは（継承の例）
### 継承の例

```html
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

## スライド 14: 継承とは（継承の実行結果）
### 実行結果
[図解] ブラウザで `inheritance.html` を開いた画面。`body`全体を囲む黒の実線枠（`border:solid`）の中に、中央揃え・20pxの「テスト」が上から黒（`h1`）、赤（`p`）、緑（`p.test`）の順に3行表示されている。各要素個別に枠線は引かれていない。

- `h1`要素のテキストは中央に揃えられ、フォントサイズが20ピクセルになりますが、色は指定されていないため、デフォルトの色で表示されます。
- 最初の`p`要素のテキストは中央揃えで、フォントサイズは20ピクセル、赤色で表示されます。
- 2番目の`p`要素は `class="test"` を持つため、中央揃えでフォントサイズは20ピクセル、テキストカラーは緑色になります。
- フォントサイズや中央揃えは継承されますが、ボーダーは継承されず`body`要素のみに適用されます。

## スライド 15: 今回のまとめ
今回のまとめです。以下のポイントを押さえておきましょう。
- **カスケード**とは、複数のCSSルールが競合する際に、適用されるスタイルを決定するルールです。
- **`!important`・セレクタの詳細度・読み込み順**を基準に、カスケードプロセスは進行します。
- CSSの**継承**とは、親要素のスタイルがその子要素に引き継がれるプロセスです。
- 大半のプロパティは継承されますが**継承されないプロパティもあります**。
