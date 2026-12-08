# 📗 第2回：[HTML/CSS] HTML まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第2回 確認問題](../../quiz/by-lesson/lesson-02-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] HTMLの基本書式の理解
- [ ] フォーム部品の扱い
- [ ] ハイパーリンクの理解

## 📘 HTML/CSS講座 基礎 / 1. Webシステムの概要/環境構築

> [📄 完全テキスト](../../text/html-css-basics/01-web-system-overview-and-setup.md) ｜ [📘 単元別ノート](../html-css-basics/01-web-system-overview-and-setup.md)

### 📌 単元要約

HTML/CSSを学ぶメリットやWebサイトの種類・構成要素、クライアントとWebサーバー間のHTTP通信（リクエスト・レスポンスの構造やステータスコード）といったWebシステムの基本仕組みを解説する単元。後半では、開発環境としてVisual Studio Code（VS Code）の導入・画面構成・おすすめ拡張機能、およびブラウザ内蔵の開発者ツールの使い方を学ぶ。

### 📝 要点サマリー

- HTMLはWebページの内容と構造を定義し、CSSは見た目やレイアウトを制御する（SEOやJavaScript学習の基礎にもなる）
- Webサイトは業務支援・コーポレート・EC・メディア・コミュニティ・ブログなどの種類があり、HTML/CSS/JS/画像/音声/動画などで構成される
- Webページ閲覧時はDNSによる名前解決後、クライアントとWebサーバー間でHTTPリクエストとHTTPレスポンスをやり取りする
- HTTPリクエストは「リクエストライン（メソッド・URI・HTTPバージョン）」「ヘッダー」「空行」「リクエストボディ」で構成される
- HTTPレスポンスは「ステータスライン（HTTPバージョン・ステータスコード・ステータスメッセージ）」「ヘッダー」「空行」「レスポンスボディ」で構成される
- VS Codeはアクティビティバー・サイドバー・エディタ・パネル・ステータスバーで構成され、Live ServerやPrettierなどの拡張機能で開発効率を高められる
- ブラウザの開発者ツール（F12 / Ctrl+Shift+I）を使うと、ElementsやNetworkなどのタブでHTML/CSSの解析やデバッグができる

### 💻 重要コマンド・コード例

**ページ9（Webシステムの概要 - Webシステムの仕組み）**

```
https://www.example.com/path/to/resource?query=param#fragment
```

**ページ17（テキストエディタと開発者ツール - テキストエディタとは）**

```
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <title>HTML基本書式</title>
  </head>
  <body>
    <h1>HTMLの基本書式</h1>
    <p>これはHTMLの基本書式の例です。</p>
  </body>
</html>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| HTTPリクエスト | クライアントからWebサーバーへリソースを要求する際に送るメッセージ。リクエストライン・ヘッダー・空行・リクエストボディで構成される。 |
| HTTPレスポンス | Webサーバーがクライアントのリクエストに応答して返すメッセージ。ステータスライン・ヘッダー・空行・レスポンスボディで構成される。 |
| HTTPメソッド | クライアントが行いたい操作を指定するもの。GET（取得）、POST（送信・作成）、PUT（更新・置換）、DELETE（削除）などがある。 |
| URL | 特定のWebリソースを指し示すアドレス。プロトコル・ドメイン名・パス・クエリパラメータ・フラグメント識別子で構成される。 |
| HTTPステータスコード | リクエストの処理結果を示す3桁の数字。2xxは正常終了（200 OK等）、3xxはリダイレクト、4xxはクライアントエラー（404 Not Found等）、5xxはサーバーエラー（500等）。 |
| DNSサーバ | ドメイン名とIPアドレスを対応づける「名前解決」を行うサーバー。 |
| SEO | 検索エンジン最適化（Search Engine Optimization）。適切なHTMLタグやメタデータで検索ランキングを向上させる取り組み。 |
| テキストエディタ | テキストデータを作成・編集するソフトウェア。シンタックスハイライトや自動補完などの機能を持つ。 |
| Visual Studio Code (VS Code) | 高機能で拡張機能によるカスタマイズが可能な人気のテキストエディタ。 |
| Live Server | 開発中のHTMLファイルをローカルサーバーで自動リロード（ホットリロード）しながらプレビューできるVS Code拡張機能。 |
| Prettier | HTML・CSS・JavaScriptなどのコードフォーマットを自動で整形してくれるVS Code拡張機能。 |
| Emmet | VS Codeに標準搭載されている、HTMLやCSSのコードを高速に記述するためのショートカット機能。 |
| 開発者ツール | ブラウザに内蔵されたWebページの解析・デバッグ用ツール。F12またはCtrl+Shift+Iで開く。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-1. HTMLとは

> [📄 完全テキスト](../../text/html-css-basics/02-01-what-is-html.md) ｜ [📘 単元別ノート](../html-css-basics/02-01-what-is-html.md)

### 📌 単元要約

HTML（HyperText Markup Language）の基本概念・特徴・歴史（HTML5やHTML Living Standard）、ファイルの作成とブラウザでの開き方を学ぶ単元。後半では、DOCTYPE宣言やhtml/head/title/meta/bodyによる基本構造、コメントの書き方、さらに構文エラーに対するブラウザの自動補正と開発者ツール・W3C Markup Validation Serviceを用いたデバッグ方法を解説する。

### 📝 要点サマリー

- HTMLはテキストにタグを付けて構造・意味を定義するマークアップ言語である
- HTML5ではセマンティックタグ（header/footer/article/section等）、新しいinputタイプ、audio/video、canvasなどが導入された
- 現在はWHATWGが管理するHTML Living Standardとして継続的に更新されている
- HTML文書は `<!DOCTYPE html>` から始まり、`<html>`（ルート要素）の中に `<head>` と `<body>` を配置する
- コメントは `<!-- ... -->` で記述し、ブラウザ画面には表示されない
- HTMLは構文エラーがあってもブラウザが自動補正して表示するため、開発者ツールやW3CのMarkup Validation Serviceで検証することが重要

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-2. HTML要素と属性

> [📄 完全テキスト](../../text/html-css-basics/02-02-html-elements-and-attributes.md) ｜ [📘 単元別ノート](../html-css-basics/02-02-html-elements-and-attributes.md)

### 📌 単元要約

HTMLの基本構成単位である「要素」と、要素に追加情報を付与する「属性」の仕組みを学ぶ単元。要素の入れ子構造（ネスト）の正しい書き方、終了タグやコンテンツを持たない「空要素」（img, br, hr, input, link, meta, source）、および開始タグ内に記述する属性（名前と値のペア・名前のみの属性）の書式を解説する。

### 📝 要点サマリー

- 要素は開始タグ・コンテンツ・終了タグで構成され、Webページの構造や内容を定義する
- 要素の中に別の要素を入れることをネスト（入れ子）といい、他の要素の中または外で正しく開始・終了する必要がある
- img、br、hr、input、link、meta、sourceなど、コンテンツと終了タグを持たない要素を「空要素」と呼ぶ
- 属性は開始タグの中に記述し、動作・識別情報・スタイルなどの追加情報を要素に付与する
- 属性には `type="submit"` のような「名前＋値」形式と、`disabled` のような「名前のみ」の形式があり、複数指定も可能

### 💻 重要コマンド・コード例

**ページ3（HTML要素と属性 - 要素とは）**

```
<p><strong>マークアップ言語</strong>は、文書の構造や意味をタグで定義します</p>
```

**ページ3（HTML要素と属性 - 要素とは）**

```
<p><strong>マークアップ言語は、文書の構造や意味をタグで定義します</p> </strong>
```

**ページ4（HTML要素と属性 - 要素とは）**

```
<img src="images/sample.png" alt="test image" />
```

**ページ6（HTML要素と属性 - 属性とは）**

```
<button type="submit" disabled>Submit</button>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 要素（HTML要素） | 開始タグ・コンテンツ・終了タグから成る、Webページの構造や内容を定義する基本構成単位。 |
| ネスト（入れ子） | 要素の中に他の要素を入れる構造。内側の要素は外側の要素の中で開始・終了しなければならない。 |
| 空要素 | 内部にコンテンツや終了タグを持たない要素。例：img, br, hr, input, link, meta, source。 |
| 属性 | 開始タグ内に記述して要素に追加情報（動作・識別情報・スタイルなど）を提供する仕組み。 |
| <br> / <hr> | 空要素の例。`<br>` は改行を挿入し、`<hr>` はセクションの区切りとなる水平線を挿入する。 |
| <link> | 外部リソース（主にCSSファイル）へのリンクを定義する空要素。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 2-3. グローバル属性

> [📄 完全テキスト](../../text/html-css-basics/02-03-global-attributes.md) ｜ [📘 単元別ノート](../html-css-basics/02-03-global-attributes.md)

### 📌 単元要約

HTMLのすべての要素に共通して使える「グローバル属性」の役割と重要性を学ぶ単元。代表的な7つのグローバル属性（class, id, style, title, hidden, dir, lang）について、それぞれの用途・コード例・ブラウザでの実行結果を具体的に解説する。

### 📝 要点サマリー

- グローバル属性はHTMLのすべての要素に共通して適用でき、一貫性・アクセシビリティ・柔軟性の向上に役立つ
- class属性は複数の要素に共通のスタイルや動作を適用するために使い、スペース区切りで複数指定できる
- id属性は要素を一意に識別するために使い、CSS（#id名）やJavaScriptから特定の要素を直接操作できる
- style属性は要素に直接インラインスタイルを適用するが、保守性が低いため使用は最小限にする
- title属性は要素にマウスホバーした際にツールチップとして表示される追加情報を提供する
- hidden属性は要素を画面・スクリーンリーダーの両方から非表示にする
- dir属性はテキストの表示方向（ltr / rtl）、lang属性はテキストの言語（SEO・翻訳・読み上げに重要）を指定する

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 HTML/CSS講座 基礎 / 3. 様々なHTML要素

> [📄 完全テキスト](../../text/html-css-basics/03-various-html-elements.md) ｜ [📘 単元別ノート](../html-css-basics/03-various-html-elements.md)

### 📌 単元要約

本単元では、Webページを論理的かつ意味的に構築するための様々なHTML要素と属性を体系的に学びます。セマンティックHTMLとセクショニング要素によるページ構造化から始まり、`<head>`内のメタ情報（meta・title・link・style・script・base）、テキストや領域の表現（p・a・strong・em・div・span等）、リスト（ul・ol・li・dl）、テーブル（table・tr・th・td・thead・tbody・tfoot）、フォーム（form・label・input・select・textarea・button）、さらに画像・動画・音声（img・video・audio）と対応フォーマットまで網羅的に習得します。

### 📝 要点サマリー

- セマンティックHTMLは要素を意味・役割通りに使い分ける手法で、可読性・アクセシビリティ・SEOの向上につながる。
- セクショニング要素（header・nav・main・section・article・aside・footer・figure・figcaption）で文書のアウトラインを構造化する。
- `<head>`内のメタ情報（meta・title・link・style・script・base）は、文字コード・SEO・外部CSS/JS読み込み・相対URLの基準などを制御する。
- strong（太字）・em（斜体）は「意味的な強調」を表し、視覚的装飾のみのb・i要素とは目的が異なる。
- divは幅いっぱいに広がるブロック要素、spanは同じ行内に収まるインライン要素としてスタイルやスクリプト適用に使う。
- リストは順序不要ならul、順序ありならol（start・reversed属性対応）、用語と説明のペアならdl・dt・ddを使い分ける。
- テーブルはcolspan（水平結合）・rowspan（垂直結合）でセル結合でき、thead・tbody・tfootで論理構造を明確化できる。
- フォームはform要素のaction（送信先）とmethod（GET/POST）で送信を制御し、labelのfor属性と入力要素のid属性を紐づける。
- input要素はtype属性（text・password・radio・checkbox等）で入力形式を切り替え、radioは同じname属性で単一選択、checkboxは複数選択になる。
- img・video・audio要素はsrc属性でメディアを指定し、imgはalt属性で代替テキスト、video/audioはcontrols属性で再生UIを提供する。

### 💻 重要コマンド・コード例

**ページ4（ページの詳細構造を示す要素 - セマンティックHTMLとは）**

```
<article>
  <header>
    <h1>HTML/CSSの基本</h1>
    <p>著者: SAK講師</p>
  </header>
  <section>
    <h2>HTML</h2>
    <p>Webページの骨組みを構築します。</p>
  </section>
  <section>
    <h2>CSS</h2>
    <p>Webページの見た目やレイアウトを制御します。</p>
  </section>
</article>
```

**ページ7（ページの詳細構造を示す要素 - セクショニング要素とは）**

```
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>セマンティックHTMLの例</title>
  <style>
    header,nav,main,section,article,figure,aside,footer {
      border: 2px solid #333;
      margin: 10px;
      padding: 10px;
      border-radius: 5px;
    }
  </style>
</head>
```

**ページ8（ページの詳細構造を示す要素 - セクショニング要素とは）**

```
<body>
  <header>
    <p>header要素です。</p>
  </header>
  <main>
    <p>main要素です。</p>
    <section>
      <p>1つ目のsection要素です。</p>
      <h1>h1要素です。</h1>
      <h2>h2要素です。</h2>
    </section>
    <section>
      <p>2つ目のsection要素です。</p>
      <article>
        <p>article要素です。</p>
      </article>
```

**ページ9（ページの詳細構造を示す要素 - セクショニング要素とは）**

```
<nav>
        <p>nav要素です。</p>
      </nav>
    </section>
    <figure>
      <p>figure要素です。</p>
    </figure>
  </main>
  <aside>
    <p>aside要素です。</p>
  </aside>
  <footer>
    <p>footerです。</p>
  </footer>
</body>
</html>
```

**ページ18（メタ情報を示す要素・属性 - meta要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name ="description" content="ページ内容を説明">
  <meta name="keywords" content="HTML, CSS">
  <meta name="author" content="SAK講師">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="refresh" content="5; url=https://example.com/">
</head>
<body>
  <p>メタ情報の表示</p>
</body>
</html>
```

**ページ20（メタ情報を示す要素・属性 - title要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>サンプルタイトル</title>
</head>
<body>
  <p>タイトルの表示</p>
</body>
</html>
```

**ページ23（メタ情報を示す要素・属性 - link要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="./common/css/link.css" type="text/css">
  <link rel="icon" href= "./common/images/list-solid.svg" sizes= " 32x32 " >
  <title>ファビコンの表示例</title>
</head>
<body>
  <p>スタイルシートを適応</p>
</body>
</html>
```

**ページ24（メタ情報を示す要素・属性 - link要素の実行結果）**

```
p {
  font-style: italic;
}
```

**ページ26（メタ情報を示す要素・属性 - style要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>p {background-color: #cccccc;}</style>
</head>
<body>
  <p>スタイル要素の確認</p>
</body>
</html>
```

**ページ29（メタ情報を示す要素・属性 - script要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <script type="text/javascript" src="./common/js/script.js"></script>
</head>
<body> <p id="example">スクリプトの使用例</p> </body>
</html>
```

**ページ29（メタ情報を示す要素・属性 - script要素の使用例）**

```
document.addEventListener("DOMContentLoaded", function() {
  const paragraph = document.querySelector("p");
  paragraph.addEventListener("click", function() {
    alert("この段落がクリックされました！");
  });
});
```

**ページ32（メタ情報を示す要素・属性 - base要素の使用例）**

```
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <base href="https://bookns.jp/" target="_blank">
  <title>Base要素の例</title>
</head>
<body>
  <a href="biz">法人サービス</a>
</body>
</html>
```

**ページ38（テキスト・特定領域を示す要素・属性 - p要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>p要素の使用例</title>
</head>
<body>
  <p>p要素は段落を表します。</p>
  <p>これは、別の段落です。</p>
</body>
</html>
```

**ページ40（テキスト・特定領域を示す要素・属性 - a要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>a要素の使用例</title>
</head>
<body>
  <p><a href="https://www.example.com">Example.com</a>へのリンクです。</p>
</body>
</html>
```

**ページ42（テキスト・特定領域を示す要素・属性 - strong要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>strong要素の使用例</title>
</head>
<body>
  <p>警告<strong>廊下は走らないでください！</strong></p>
</body>
</html>
```

**ページ44（テキスト・特定領域を示す要素・属性 - em要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>em要素の使用例</title>
</head>
<body>
  <p>em要素は、<em>意味的な強調</em>に使用されます。</p>
</body>
</html>
```

**ページ46（テキスト・特定領域を示す要素・属性 - u要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>u要素の使用例</title>
</head>
<body>
  <p>この文では、特定の単語に<u>下線</u>を引いています。</p>
</body>
</html>
```

**ページ52（テキスト・特定領域を示す要素・属性 - div要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>div要素の例</title>
  <style>.content{background-color: yellow;}</style>
</head>
<body>
  <div class="content">この部分はdiv要素で囲まれています。</div>
</body>
</html>
```

**ページ54（テキスト・特定領域を示す要素・属性 - span要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>span要素の使用例</title>
  <style>.highlight {color: red;font-weight: bold;}</style>
</head>
<body>
  <p>この文の一部を<span class="highlight">強調表示</span>しています。</p>
</body>
</html>
```

**ページ56（テキスト・特定領域を示す要素・属性 - br要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>br要素の例</title>
</head>
<body>
  br要素は<br>
  テキストの途中で改行を挿入します<br>
</body>
</html>
```

**ページ58（テキスト・特定領域を示す要素・属性 - hr要素）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>hr要素の例</title>
</head>
<body>
  <h2>記事1: テクノロジーの進化</h2><p>近年、テクノロジーは急速に進化しています。</p>
  <hr>
  <h2>記事2: 環境問題について</h2><p>環境保護の重要性はますます高まっています。</p>
</body>
</html>
```

**ページ64（リストを示す要素・属性 - li要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>li要素の使用例</title>
</head>
<body>
  <ol>
    <li>アイテム1</li>
    <li value="10">アイテム10</li>
    <li>アイテム11</li>
  </ol>
</body>
</html>
```

**ページ67（リストを示す要素・属性 - ul要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ul要素の使用例</title>
</head>
<body>
  <p>白円のマーカー</p>
  <ul type="circle">
    <li>リンゴ</li>
    <li>オレンジ</li>
  </ul>
</body>
</html>
```

**ページ70（リストを示す要素・属性 - ol要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ol要素の使用例</title>
</head>
<body>
  <p>リストの逆順指定</p>
  <ol reversed>
    <li>アイテム1</li>
    <li>アイテム2</li>
  </ol>
</body>
</html>
```

**ページ73（リストを示す要素・属性 - dl・dt・dd要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>dl・dt・dd要素の使用例</title>
</head>
<body>
  <dl>
    <dt>野球</dt>
    <dd>バットとボールを使って得点を競うスポーツ</dd>
    <dt>サッカー</dt>
    <dd>サッカーボールを相手のゴールに入れて得点を競うスポーツ</dd>
  </dl>
</body>
</html>
```

**ページ79（テーブルを示す要素・属性 - colspanとrowspan）**

```
<table>
  <tr> <th></th> <th></th> <th></th> </tr>
  <tr> <th></th> <th></th> <th></th> </tr>
</table>
```

**ページ79（テーブルを示す要素・属性 - colspanとrowspan）**

```
<table>
  <tr> <th colspan="2"></th> </tr>
  <tr> <td></td> <td rowspan="2"></td> </tr>
  <tr> <td></td> </tr>
</table>
```

**ページ80（テーブルを示す要素・属性 - table要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>table・tr・th・td要素の使用例</title>
</head>
<body>
  <table border="1">
    <tr><th colspan="3">商品一覧</th></tr>
    <tr><th>商品名</th><th>カテゴリ</th><th>価格</th></tr>
    <tr><td>リンゴ</td><td>果物</td><td rowspan="2">150円</td></tr>
    <tr><td>なす</td><td>野菜</td></tr>
  </table>
</body>
</html>
```

**ページ83（テーブルを示す要素・属性 - thead・tbody・tfoot要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <title>thead, tbody, tfoot の使用例</title>
  <style>thead{background-color:#90EE90;}tfoot{background-color:#ADD8E6;}</style>
</head>
<body>
  <table border="1">
    <thead><tr><th>製品名</th><th>カテゴリ</th><th>価格</th></tr></thead>
    <tbody><tr><td>リンゴ</td><td>果物</td><td>150円</td></tr></tbody>
    <tfoot><tr><td colspan="2">合計</td><td>150円</td></tr></tfoot>
  </table>
</body>
</html>
```

**ページ89（フォームを示す要素・属性 - label要素）**

```
<input type="radio" id="male" >
<label for="male">男性</label>
<input type="radio" id="female" >
<label for="female">女性</label>
```

**ページ90（フォームを示す要素・属性 - form要素とlabel要素の使用例）**

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>form要素の使用例</title>
</head>
<body>
  <form name="form" action="form_next.html" method="get">
    <label for="name">名前:</label>
    <input type="text" id="name" name="name">
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ91（フォームを示す要素・属性 - form要素とlabel要素の実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはform_next.htmlです。</p>
</body>
</html>
```

**ページ93（フォームを示す要素・属性 - input要素の使用例①）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8"> <title>Input要素の使用例1</title>
</head>
<body>
  <form action="input1_next.html" method="post">
    <label for="name">名前:</label>
    <input type="text" id="name" name="name" placeholder="太郎"><br>
    <label for="password">パスワード:</label>
    <input type="password" id="password" name="pw"><br>
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ94（フォームを示す要素・属性 - input要素の使用例① 実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはinput1_next.htmlです。</p>
</body>
</html>
```

**ページ95（フォームを示す要素・属性 - input要素の使用例②）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8"><title>Input要素の使用例2</title>
</head>
<body>
  <form action= "input2_next.html" method="post">
    性別:<input type="radio" id="male" name="gender" value="male">
    <label for="male">男性</label>
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">女性</label><br>
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ96（フォームを示す要素・属性 - input要素の使用例② 実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはinput2_next.htmlです。</p>
</body>
</html>
```

**ページ97（フォームを示す要素・属性 - input要素の使用例③）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8"><title>Input要素の使用例3</title>
</head>
<body>
  <form action="input3_next.html" method="post">
    趣味:<input type="checkbox" id="reading" name="hobby" value="reading">
    <label for="reading">読書</label>
    <input type="checkbox" id="sports" name="hobby" value="sports">
    <label for="sports">スポーツ</label>
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ98（フォームを示す要素・属性 - input要素の使用例③ 実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはinput3_next.htmlです。</p>
</body>
</html>
```

**ページ100（フォームを示す要素・属性 - select要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8"><title>select要素の使用例</title>
</head>
<body>
  <form action="select_next.html" method="post">
    <select name="country" required>
      <option value="JP" selected>日本</option>
      <option value="US">アメリカ</option>
    </select>
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ101（フォームを示す要素・属性 - select要素の実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはselect_next.htmlです。</p>
</body>
</html>
```

**ページ103（フォームを示す要素・属性 - textarea要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>textarea要素の使用例</title>
</head>
<body>
  <form action="textarea_next.html" method="post">
    <textarea name="textarea" cols="50" rows="3">複数行の入力が可能</textarea>
    <button type="submit">送信</button>
  </form>
</body>
</html>
```

**ページ104（フォームを示す要素・属性 - textarea要素の実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはtextarea_next.htmlです。</p>
</body>
</html>
```

**ページ106（フォームを示す要素・属性 - button要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>button要素の使用例</title>
</head>
<body>
  <form action="button_next.html" method="post">
    <input type="text" id="name" name="name" required>
    <button type="submit">送信</button>
    <button type="reset">リセット</button>
  </form>
</body>
</html>
```

**ページ107（フォームを示す要素・属性 - button要素の実行結果）**

```
<!DOCTYPE html>
<html>
<body>
  <p>これはbutton_next.htmlです。</p>
</body>
</html>
```

**ページ112（画像・動画・音声を示す要素・属性 - img要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>img要素の使用例</title>
</head>
<body>
  <img src="./common/images/example.jpg" alt="サンプル画像1"
    width="300" height="200" title="サンプル画像">
  <img src="./common/images/example.jpg" alt="サンプル画像1"
    width= "50%" height= "50%" title="サンプル画像">
</body>
</html>
```

**ページ116（画像・動画・音声を示す要素・属性 - video要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>video要素の使用例</title>
</head>
<body>
  <video src= "./common/audio/sample.mp4" controls width="640" height="360">
  </video>
</body>
</html>
```

**ページ119（画像・動画・音声を示す要素・属性 - audio要素の使用例）**

```
<!DOCTYPE html>
<head>
  <meta charset="UTF-8">
  <title>audio要素の使用例</title>
</head>
<body>
  <audio src="./common/audio/sample.mp3" controls>
  </audio>
</body>
</html>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| セマンティックHTML | HTML要素を意味や役割に応じて適切に使用し、Webページを論理的かつ明確に表現する記述方法。可読性・アクセシビリティ・SEOが向上する。 |
| セクショニング要素 | header・nav・main・section・article・aside・footerなど、HTML文書内のセクションやアウトラインを定義する要素群。 |
| <header> / <footer> | ページやセクションのヘッダー（上部領域）およびフッター（下部領域）を定義する要素。 |
| <main> / <aside> | mainは文書の主要なコンテンツ、asideはサイドバーや引用などの補足情報を表す要素。 |
| <article> / <section> | articleはブログやニュースなど独立したコンテンツ、sectionは論理的に関連する内容をまとめるセクションを表す。 |
| <figure> / <figcaption> | figureは画像や図表とキャプションをグループ化し、figcaptionはその説明文を記載する要素。 |
| <meta> | 文字エンコーディング（charset）、ページ説明（name="description"）、表示領域（viewport）、リダイレクト（http-equiv="refresh"）などのメタデータを定義する。 |
| <title> | ブラウザのタブや検索エンジンの結果ページに表示される文書タイトルを指定する要素。 |
| <link> | 外部CSSスタイルシート（rel="stylesheet"）やファビコン（rel="icon"）など外部リソースへのリンクを指定する要素。 |
| <style> | HTML文書内にインライン（内部スタイルシート）でCSSを直接記述するための要素。 |
| <script> | JavaScriptコードの定義や外部JavaScriptファイルの読み込み（src属性、async属性など）を行う要素。 |
| <base> | `<head>`内で1回だけ使用でき、ページ内のすべての相対URLの基準となるURL（href属性）を指定する要素。 |
| <p> / <a> | pは段落を表すブロック要素。aはアンカータグ（リンク）を表し、href属性でリンク先URLを指定する。 |
| <strong> / <em> | テキストを意味的に強調する要素。strongは太字、emは斜体で表示される（視覚的強調のb・i要素とは区別される）。 |
| <u> | テキストに下線を引く要素。HTML5では外国語・スペルミス・新用語など特定の用語を示す用途でも使われる。 |
| <div> / <span> | divはブロックを作成するブロック要素、spanはテキストの一部を囲むインライン要素。スタイルやスクリプト適用に使う。 |
| <br> / <hr> | brはテキスト途中で改行を挿入する要素。hrはコンテンツの区切りを示す水平線を挿入する要素。 |
| <ul> / <ol> / <li> | ulは順序なしリスト（箇条書き）、olは順序付きリスト（番号付き、start・reversed属性対応）、liは各項目（ol内でvalue属性により番号指定可）。 |
| <dl> / <dt> / <dd> | 用語の説明リスト（dl）を構成する要素。dtが用語、ddがその説明を表し、用語集やFAQに適する。 |
| <table> / <tr> / <th> / <td> | テーブル全体（table）、行（tr）、ヘッダーセル（th）、データセル（td）を定義する要素群。 |
| colspan / rowspan | テーブルのセルを結合する属性。colspanは水平方向（列）、rowspanは垂直方向（行）に指定数分のセルを結合する。 |
| <thead> / <tbody> / <tfoot> | テーブルをヘッダー・ボディ（データ）・フッターの3つに論理的に分割し、意味付けやアクセシビリティを高める要素。 |
| <form> | フォーム全体を囲む要素。action属性で送信先URL、method属性で送信方法（GET/POST）、enctype属性でデータ形式を指定する。 |
| <label> | フォーム入力要素にラベルを提供する要素。for属性に入力要素のidを指定することで、ラベルクリック時に入力要素へフォーカスできる。 |
| <input> | ユーザー入力を受け付ける基本要素。type属性（text・password・email・radio・checkbox・hidden・submit等）で種類を指定する。 |
| <select> / <option> | selectはドロップダウンリストを作成し、optionで各選択肢を定義する。selected属性で初期選択、multiple属性で複数選択を指定できる。 |
| <textarea> / <button> | textareaは複数行テキスト入力欄（rows・cols属性でサイズ指定）。buttonはボタンを作成（type="submit"で送信、"reset"でクリア）。 |
| <img> / <video> / <audio> | それぞれ画像・動画・音声を埋め込む要素。imgはalt属性で代替テキスト、video・audioはcontrols・autoplay・loop・muted属性などを使用する。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
