# 2-3. グローバル属性

- **教材**: HTML/CSS講座 基礎
- **スライド数**: 20枚

## 要約

HTMLのすべての要素に共通して使える「グローバル属性」の役割と重要性を学ぶ単元。代表的な7つのグローバル属性（class, id, style, title, hidden, dir, lang）について、それぞれの用途・コード例・ブラウザでの実行結果を具体的に解説する。

---

## 2-3. グローバル属性

### P1. 今回の内容
- グローバル属性とは
- 代表的なグローバル属性

### P2. グローバル属性
- グローバル属性とは（今回のトピック）
- 代表的なグローバル属性

### P3. グローバル属性 - グローバル属性とは
HTMLのすべての要素に適用できる属性を**グローバル属性**と言います。
- **一貫性の向上**: ページ全体で一貫したスタイルや動作を適用するのに役立ちます。
- **アクセシビリティの向上**: ツールチップ（`title`）・言語（`lang`）などを指定することで向上します。
- **柔軟性の提供**: カスタムデータ属性（`data-*`）や非表示属性（`hidden`）でインタラクティブな機能を実現します。

### P4. グローバル属性
- グローバル属性とは
- 代表的なグローバル属性（今回のトピック）

### P5. グローバル属性 - 代表的なグローバル属性
| 属性名 | 説明 |
| --- | --- |
| `class` | 複数の要素に共通のスタイルや動作を適用（スペース区切りで複数指定可）。 |
| `id` | 要素を一意に識別。CSSやJavaScriptで特定要素を操作する際に便利。 |
| `style` | 要素に直接スタイルを適用。メンテナンスが難しいため使用は最小限が望ましい。 |
| `title` | 要素に追加情報を提供。マウスホバー時にツールチップが表示される。 |
| `hidden` | 要素を非表示にする。CSSやJavaScriptを使って表示することも可能。 |
| `dir` | テキストの表示方向を指定（`ltr`: 左から右 / `rtl`: 右から左）。 |
| `lang` | 要素内のテキストの言語を指定。SEOやアクセシビリティの向上に役立つ。 |

### P6-P7. ① class属性（`class_attr.html`）
HTML要素に対してCSSスタイルを適用するためのクラス名を指定します。同じクラス名を持つ複数の要素に同じスタイルを適用できます。

```html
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

実行結果：1つ目と3つ目の段落に黄色の背景と太字が適用されます。

### P8-P9. ② id属性（`id_attr.html`）
HTML要素に一意の識別子を付与する属性です。

```html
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

実行結果：`id="special"` の段落のみ背景色が水色になります。
> **CHECK**: `class` 属性は複数の要素に共通のスタイルや動作を適用、`id` 属性は要素を一意に識別するために使用されます。

### P10-P11. ③ style属性（`style_attr.html`）
要素に直接インラインスタイルを適用します（保守性が低いため使用は最小限にする）。

```html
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

### P12-P13. ④ title属性（`title_attr.html`）
要素にマウスホバーするとツールチップとして表示される追加情報を提供します。

```html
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

### P14-P15. ⑤ hidden属性（`hidden_attr.html`）
要素を非表示にし、スクリーンリーダーからも無視させます。

```html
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

### P16-P17. ⑥ dir属性（`dir_attr.html`）
テキストの表示方向を `ltr`（左から右・デフォルト）または `rtl`（右から左）で指定します。

```html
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

### P18-P19. ⑦ lang属性（`lang_attr.html`）
ドキュメントや要素内のテキストの言語を指定します（検索エンジン・翻訳ツール・スクリーンリーダーにとって重要）。

```html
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

### P20. 今回のまとめ
- グローバル属性とは、HTMLのすべての要素に共通して使える属性のことです。
- `class` 属性は複数の要素に共通のスタイルを指定、`id` 属性は一意に特定した要素にスタイルを指定する際に便利です。
- `style` 属性はインラインスタイル、`title` 属性はツールチップ、`hidden` 属性は非表示、`dir` 属性は表示方向、`lang` 属性は言語を指定します。
