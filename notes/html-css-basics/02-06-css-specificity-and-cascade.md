# 📘 HTML/CSS講座 基礎 / 2-6. CSSの優先度とカスケード 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/02-06-css-specificity-and-cascade.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第3回まとめ](../by-lesson/lesson-03.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] CSSの基本書式の理解
- [ ] セレクタの種類の把握
- [ ] classセレクタの指定方法

## 📌 単元要約

CSSのカスケードは、複数のスタイルルールが競合した際にどれを適用するかを決める仕組みです。優先順位は「!important」→「セレクタの詳細度 (a,b,c,d)」→「読み込み順（後勝ち）」の基準で決定されます。また、親要素のスタイルが子要素に引き継がれる「継承」の仕組みと、border・margin・paddingのように継承されないプロパティの違いを学びます。

## 📝 要点サマリー

- カスケードとは、複数のCSSルールが競合したときに適用されるスタイルを決定する仕組み
- カスケードの判断基準は「!important」「セレクタの詳細度」「読み込み順」の3つ
- !important が付いたスタイルは他のどのスタイルよりも最優先される
- セレクタの詳細度は (a: インライン, b: ID, c: クラス/属性/擬似クラス, d: タグ/擬似要素) の4つの数値で表される
- 詳細度が同じ場合は、後から読み込まれた（後に記述された）スタイルが優先される
- CSSの継承とは、親要素のスタイル（font-size, text-align, colorなど）が子要素に引き継がれる仕組み
- margin・padding・border などのレイアウト系プロパティは子要素に継承されない

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| カスケード (Cascade) | 複数のCSSルールが同じ要素に対して競合したとき、どのスタイルを適用するかを決定するルール。 |
| !important | プロパティ値の末尾に付けることで、他のどのスタイルよりも最優先で適用させる指定。 |
| セレクタの詳細度 (Specificity) | セレクタの具体性を (a,b,c,d) の4つの数値で評価し、優先順位を決める指標。 |
| 読み込み順（後勝ち） | 同じ詳細度のルールが複数ある場合、後から読み込まれた・後に記述されたスタイルが優先される原則。 |
| 継承 (Inheritance) | 親要素に指定したスタイルが、その子要素にも自動的に引き継がれるCSSの仕組み。 |
| 非継承プロパティ | margin・padding・border など、親要素に指定しても子要素には引き継がれないプロパティ。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
