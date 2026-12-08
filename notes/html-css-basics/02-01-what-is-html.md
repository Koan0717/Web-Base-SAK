# 📘 HTML/CSS講座 基礎 / 2-1. HTMLとは 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/02-01-what-is-html.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第2回まとめ](../by-lesson/lesson-02.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] HTMLの基本書式の理解
- [ ] フォーム部品の扱い
- [ ] ハイパーリンクの理解

## 📌 単元要約

HTML（HyperText Markup Language）の基本概念・特徴・歴史（HTML5やHTML Living Standard）、ファイルの作成とブラウザでの開き方を学ぶ単元。後半では、DOCTYPE宣言やhtml/head/title/meta/bodyによる基本構造、コメントの書き方、さらに構文エラーに対するブラウザの自動補正と開発者ツール・W3C Markup Validation Serviceを用いたデバッグ方法を解説する。

## 📝 要点サマリー

- HTMLはテキストにタグを付けて構造・意味を定義するマークアップ言語である
- HTML5ではセマンティックタグ（header/footer/article/section等）、新しいinputタイプ、audio/video、canvasなどが導入された
- 現在はWHATWGが管理するHTML Living Standardとして継続的に更新されている
- HTML文書は `<!DOCTYPE html>` から始まり、`<html>`（ルート要素）の中に `<head>` と `<body>` を配置する
- コメントは `<!-- ... -->` で記述し、ブラウザ画面には表示されない
- HTMLは構文エラーがあってもブラウザが自動補正して表示するため、開発者ツールやW3CのMarkup Validation Serviceで検証することが重要

## 💻 重要コマンド・コード例

**ページ3（HTMLとは - HTMLの基本）**

```
<p>HTMLはマークアップ言語</p>
```

**ページ11（HTMLとは - HTMLの構造）**

```
<p>マークアップ言語とは</p>
```

**ページ11（HTMLとは - HTMLの構造）**

```
<i>マークアップ言語とは</i>
```

**ページ11（HTMLとは - HTMLの構造）**

```
<b>マークアップ言語とは</b>
```

**ページ12（HTMLとは - HTMLの構造）**

```
<!--HTML5のDOCTYPE書式-->
<!DOCTYPE html>
```

**ページ12（HTMLとは - HTMLの構造）**

```
<!-- HTML4以前のDOCTYPE書式-->
<!-- HTML 4.01 Strict（厳格モード） -->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
  "http://www.w3.org/TR/html4/strict.dtd">
```

**ページ13（HTMLとは - HTMLの構造）**

```
<!DOCTYPE html>
<html>
<head>
  <title>ページのタイトル</title>
</head>
<body>
  <h1>見出し1</h1>
  <p>これは段落です。</p>
</body>
</html>
```

**ページ15（HTMLとは - HTMLの構造）**

```
<!DOCTYPE html>
<html>
  <head>
<title>コメントの使用例</title>
  </head>
  <body>
    <!-- コメントを記述する例 -->
    <p>コメントは画面に表示されません。</p>
  </body>
</html>
```

**ページ18（HTMLとは - HTMLの構造）**

```
<!DOCTYPE html>
<html>
  <head><title>誤った構文のHTML</title></head>
  <body>
    <p>このp要素は、終了タグがありません。
    <strong>入れ子構造が<em>誤っています。</strong> </em>
  </body>
</html>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| HTML | HyperText Markup Language。Webページのコンテンツを構造化し枠組みを定義するマークアップ言語。 |
| マークアップ | テキストにタグや記号を追加して、構造・意味・表示形式を定義する手法。 |
| HTML Living Standard | 2019年以降、WHATWGによって管理され継続的に更新されている最新のHTML標準。 |
| <!DOCTYPE html> | HTML5で書かれた文書であることを示すドキュメントタイプ宣言。文書の先頭に記述する。 |
| html要素 | ページの全てのコンテンツを囲むルート要素。 |
| head要素 | ページのタイトル、文字コード宣言、CSS、SEO向けキーワードなどメタ情報を記述する要素。 |
| meta要素 | 文字エンコーディング（UTF-8等）などのメタデータを指定する要素。 |
| title要素 | ページのタイトルを設定する要素。ブラウザのタブに表示される。 |
| body要素 | テキスト・画像・リンクなど、画面に表示される主なコンテンツを含める要素。 |
| HTMLコメント | `<!--` と `-->` で囲んだ記述。ブラウザには表示されず、メモや説明に使う。 |
| 構文エラー / 論理エラー | 構文エラーはスペルミス等の文法違反、論理エラーは構文は正しいが意図通り動かないエラー。 |
| Markup Validation Service | W3Cが管理する、HTMLが正しい構文で記述されているかを検証するサービス（Nu Html Checker）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
