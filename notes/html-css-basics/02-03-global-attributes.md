# 📘 HTML/CSS講座 基礎 / 2-3. グローバル属性 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/02-03-global-attributes.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第2回まとめ](../by-lesson/lesson-02.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] HTMLの基本書式の理解
- [ ] フォーム部品の扱い
- [ ] ハイパーリンクの理解

## 📌 単元要約

HTMLのすべての要素に共通して使える「グローバル属性」の役割と重要性を学ぶ単元。代表的な7つのグローバル属性（class, id, style, title, hidden, dir, lang）について、それぞれの用途・コード例・ブラウザでの実行結果を具体的に解説する。

## 📝 要点サマリー

- グローバル属性はHTMLのすべての要素に共通して適用でき、一貫性・アクセシビリティ・柔軟性の向上に役立つ
- class属性は複数の要素に共通のスタイルや動作を適用するために使い、スペース区切りで複数指定できる
- id属性は要素を一意に識別するために使い、CSS（#id名）やJavaScriptから特定の要素を直接操作できる
- style属性は要素に直接インラインスタイルを適用するが、保守性が低いため使用は最小限にする
- title属性は要素にマウスホバーした際にツールチップとして表示される追加情報を提供する
- hidden属性は要素を画面・スクリーンリーダーの両方から非表示にする
- dir属性はテキストの表示方向（ltr / rtl）、lang属性はテキストの言語（SEO・翻訳・読み上げに重要）を指定する

## 💻 重要コマンド・コード例

**ページ6（グローバル属性 - 代表的なグローバル属性（class属性））**

```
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

**ページ8（グローバル属性 - 代表的なグローバル属性（id属性））**

```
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

**ページ10（グローバル属性 - 代表的なグローバル属性（style属性））**

```
<!DOCTYPE html>
<html>
<head>
  <title>style属性の使用例</title>
</head>
<body>
  <div style="text-align: center;">
    <p>このテキストは中央揃えで表示されます。</p>
  </div>
</body>
</html>
```

**ページ12（グローバル属性 - 代表的なグローバル属性（title属性））**

```
<!DOCTYPE html>
<html>
<head>
  <title>title属性の使用例</title>
</head>
<body>
  <a href="https://www.example.com" title="Example.comに移動">Example.com</a>
</body>
</html>
```

**ページ14（グローバル属性 - 代表的なグローバル属性（hidden属性））**

```
<!DOCTYPE html>
<html>
<head>
  <title>hidden属性の使用例</title>
</head>
<body>
  <p>このテキストは表示され、スクリーンリーダーで読み上げられます。</p>
  <p hidden>このテキストは非表示で、スクリーンリーダーにも無視されます。</p>
</body>
</html>
```

**ページ16（グローバル属性 - 代表的なグローバル属性（dir属性））**

```
<!DOCTYPE html>
<html>
<head>
  <title>dir属性の使用例</title>
</head>
<body>
  <p dir="rtl">これは右から左に表示されるテキストです。</p>
  <p>これは左から右に表示される通常のテキストです。</p>
</body>
</html>
```

**ページ18（グローバル属性 - 代表的なグローバル属性（lang属性））**

```
<!DOCTYPE html>
<html lang="en-US">
<head>
  <meta charset="UTF-8">
  <title>lang属性の使用例</title>
</head>
<body>
  <p>This document is in English.</p>
</body>
</html>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| グローバル属性 | HTMLのすべての要素に共通して適用できる属性。 |
| class属性 | 複数の要素に共通のCSSスタイルや動作を適用するためのクラス名を指定する属性（スペース区切りで複数可）。 |
| id属性 | ページ内で要素を一意に識別するための識別子を付与する属性。CSSでは `#id名` で指定する。 |
| style属性 | 要素に直接インラインスタイルを適用する属性。保守性が低いため最小限の使用が望ましい。 |
| title属性 | マウスホバー時にツールチップとして表示される追加情報を要素に提供する属性。 |
| hidden属性 | 要素を非表示にし、スクリーンリーダーからも無視させる属性。CSSやJSで表示切替も可能。 |
| dir属性 | テキストの表示方向を指定する属性。`ltr`（左から右）または `rtl`（右から左）を指定する。 |
| lang属性 | 要素内のテキストの言語（例: `ja`, `en-US`）を指定する属性。SEOやアクセシビリティに重要。 |
| data-*属性 | JavaScriptでのデータ操作などに使えるカスタムデータ属性。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
