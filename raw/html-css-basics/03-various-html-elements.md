# 3. 様々なHTML要素

- 書籍: HTML/CSS講座 基礎
- 単元ID: 3
- 総スライド数: 122枚

## 要約

本単元では、Webページを論理的かつ意味的に構築するための様々なHTML要素と属性を体系的に学びます。セマンティックHTMLとセクショニング要素によるページ構造化から始まり、`<head>`内のメタ情報（meta・title・link・style・script・base）、テキストや領域の表現（p・a・strong・em・div・span等）、リスト（ul・ol・li・dl）、テーブル（table・tr・th・td・thead・tbody・tfoot）、フォーム（form・label・input・select・textarea・button）、さらに画像・動画・音声（img・video・audio）と対応フォーマットまで網羅的に習得します。

## 重要ポイント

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

## 重要用語（28語）

| 用語 | 意味 |
| --- | --- |
| `セマンティックHTML` | HTML要素を意味や役割に応じて適切に使用し、Webページを論理的かつ明確に表現する記述方法。可読性・アクセシビリティ・SEOが向上する。 |
| `セクショニング要素` | header・nav・main・section・article・aside・footerなど、HTML文書内のセクションやアウトラインを定義する要素群。 |
| `<header> / <footer>` | ページやセクションのヘッダー（上部領域）およびフッター（下部領域）を定義する要素。 |
| `<main> / <aside>` | mainは文書の主要なコンテンツ、asideはサイドバーや引用などの補足情報を表す要素。 |
| `<article> / <section>` | articleはブログやニュースなど独立したコンテンツ、sectionは論理的に関連する内容をまとめるセクションを表す。 |
| `<figure> / <figcaption>` | figureは画像や図表とキャプションをグループ化し、figcaptionはその説明文を記載する要素。 |
| `<meta>` | 文字エンコーディング（charset）、ページ説明（name="description"）、表示領域（viewport）、リダイレクト（http-equiv="refresh"）などのメタデータを定義する。 |
| `<title>` | ブラウザのタブや検索エンジンの結果ページに表示される文書タイトルを指定する要素。 |
| `<link>` | 外部CSSスタイルシート（rel="stylesheet"）やファビコン（rel="icon"）など外部リソースへのリンクを指定する要素。 |
| `<style>` | HTML文書内にインライン（内部スタイルシート）でCSSを直接記述するための要素。 |
| `<script>` | JavaScriptコードの定義や外部JavaScriptファイルの読み込み（src属性、async属性など）を行う要素。 |
| `<base>` | `<head>`内で1回だけ使用でき、ページ内のすべての相対URLの基準となるURL（href属性）を指定する要素。 |
| `<p> / <a>` | pは段落を表すブロック要素。aはアンカータグ（リンク）を表し、href属性でリンク先URLを指定する。 |
| `<strong> / <em>` | テキストを意味的に強調する要素。strongは太字、emは斜体で表示される（視覚的強調のb・i要素とは区別される）。 |
| `<u>` | テキストに下線を引く要素。HTML5では外国語・スペルミス・新用語など特定の用語を示す用途でも使われる。 |
| `<div> / <span>` | divはブロックを作成するブロック要素、spanはテキストの一部を囲むインライン要素。スタイルやスクリプト適用に使う。 |
| `<br> / <hr>` | brはテキスト途中で改行を挿入する要素。hrはコンテンツの区切りを示す水平線を挿入する要素。 |
| `<ul> / <ol> / <li>` | ulは順序なしリスト（箇条書き）、olは順序付きリスト（番号付き、start・reversed属性対応）、liは各項目（ol内でvalue属性により番号指定可）。 |
| `<dl> / <dt> / <dd>` | 用語の説明リスト（dl）を構成する要素。dtが用語、ddがその説明を表し、用語集やFAQに適する。 |
| `<table> / <tr> / <th> / <td>` | テーブル全体（table）、行（tr）、ヘッダーセル（th）、データセル（td）を定義する要素群。 |
| `colspan / rowspan` | テーブルのセルを結合する属性。colspanは水平方向（列）、rowspanは垂直方向（行）に指定数分のセルを結合する。 |
| `<thead> / <tbody> / <tfoot>` | テーブルをヘッダー・ボディ（データ）・フッターの3つに論理的に分割し、意味付けやアクセシビリティを高める要素。 |
| `<form>` | フォーム全体を囲む要素。action属性で送信先URL、method属性で送信方法（GET/POST）、enctype属性でデータ形式を指定する。 |
| `<label>` | フォーム入力要素にラベルを提供する要素。for属性に入力要素のidを指定することで、ラベルクリック時に入力要素へフォーカスできる。 |
| `<input>` | ユーザー入力を受け付ける基本要素。type属性（text・password・email・radio・checkbox・hidden・submit等）で種類を指定する。 |
| `<select> / <option>` | selectはドロップダウンリストを作成し、optionで各選択肢を定義する。selected属性で初期選択、multiple属性で複数選択を指定できる。 |
| `<textarea> / <button>` | textareaは複数行テキスト入力欄（rows・cols属性でサイズ指定）。buttonはボタンを作成（type="submit"で送信、"reset"でクリア）。 |
| `<img> / <video> / <audio>` | それぞれ画像・動画・音声を埋め込む要素。imgはalt属性で代替テキスト、video・audioはcontrols・autoplay・loop・muted属性などを使用する。 |

## 確認問題（12問）

### Q1. [選択] セマンティックHTMLを採用する主なメリットとして、スライドで挙げられている3つの組み合わせはどれか？
- A. 可読性の向上・アクセシビリティの向上・SEO（検索エンジン最適化）
- B. 通信速度の高速化・データベース連携・暗号化の強化
- C. ブラウザ互換性の完全保証・画像圧縮・自動翻訳
- D. JavaScript不要化・CSS自動生成・サーバー負荷軽減

**正解:** A. 可読性の向上・アクセシビリティの向上・SEO（検索エンジン最適化）

**解説:** セマンティックHTMLにより人間と機械の双方にとって文書構造が理解しやすくなり、可読性・アクセシビリティ・SEOの3つが向上します。

### Q2. [穴埋め] HTML文書内で相対URLの基準となるURLを指定するには、`<head>`内に1回だけ [ ____ ] 要素を記述する。

**正解:** base

**解説:** `<base href="...">` を`<head>`内に記述すると、ページ内のすべての相対URLの基準として設定されます。

### Q3. [選択] テキストの一部を「意味的に強調」して斜体で表示したい場合に使用する要素はどれか？
- A. <i>
- B. <em>
- C. <strong>
- D. <b>

**正解:** B. <em>

**解説:** `<em>`は意味的な強調を表し、通常は斜体で表示されます。`<i>`は視覚的な斜体表示、`<strong>`は意味的な強調（太字）です。

### Q4. [穴埋め] スタイルやスクリプトを適用するために、周囲のテキストと同じ行内で特定のテキスト部分だけを囲むインライン要素は [ ____ ] 要素である。

**正解:** span

**解説:** `<span>`はインライン要素のため改行されず、文中の特定部分だけにスタイルを適用したい場合に便利です（ブロック要素は`<div>`）。

### Q5. [選択] 順序付きリスト（`<ol>`）の番号を逆順で表示したいときに指定する属性はどれか？
- A. start
- B. value
- C. reversed
- D. type="desc"

**正解:** C. reversed

**解説:** `<ol reversed>`のように値なしの`reversed`属性を指定すると、リストの最後の項目から逆順に番号が付きます。

### Q6. [穴埋め] 用語集やFAQのように「用語」と「その説明」のペアをリスト化する場合、全体を`<dl>`で囲み、用語を`<dt>`、説明を [ ____ ] 要素で記述する。

**正解:** dd

**解説:** 説明リストは`<dl>`の中に用語を表す`<dt>`と、その説明を表す`<dd>`をペアで配置します。

### Q7. [選択] テーブルのセルを「垂直方向（行）」に2つ分結合したい場合に指定する属性と値はどれか？
- A. colspan="2"
- B. rowspan="2"
- C. merge="2"
- D. span="2"

**正解:** B. rowspan="2"

**解説:** `rowspan`は垂直方向（行）の結合、`colspan`は水平方向（列）の結合を指定します。

### Q8. [選択] フォームでファイルをアップロードする際に、`<form>`要素の`enctype`属性に指定すべき値はどれか？
- A. application/x-www-form-urlencoded
- B. text/plain
- C. multipart/form-data
- D. application/json

**正解:** C. multipart/form-data

**解説:** 通常のフォーム送信は`application/x-www-form-urlencoded`（デフォルト）、ファイルアップロード時は`multipart/form-data`を使用します。

### Q9. [穴埋め] `<label>`要素をクリックしたときに対応する入力要素へ自動フォーカスさせるには、`<label>`の [ ____ ] 属性に入力要素の`id`属性と同じ値を指定する。

**正解:** for

**解説:** `<label for="male">`と`<input id="male">`のように`for`属性と`id`属性を一致させることで関連付けられます。

### Q10. [記述] フォーム送信における `GET` メソッドと `POST` メソッドのデータの送信方法の違いを簡潔に説明しなさい。

**正解:** GETメソッドは入力データをURLのクエリパラメータとして含めて送信し、POSTメソッドは入力データをHTTPリクエストのボディに含めて送信する。

**解説:** GETはURLにデータが付加されるため閲覧・共有しやすい一方、POSTはリクエストボディに格納されるためパスワード等の送信に適しています。

### Q11. [選択] HTMLで表示できる画像フォーマットのうち、XMLベースのベクター画像でアイコンやロゴの表示に適しているものはどれか？
- A. JPEG
- B. PNG
- C. GIF
- D. SVG

**正解:** D. SVG

**解説:** SVG（.svg）はW3Cにより開発されたXMLベースのベクター画像フォーマットで、拡大しても劣化せずアイコンやロゴに適しています。

### Q12. [記述] `<img>`要素の`alt`属性の役割と、`<video>`・`<audio>`要素の`controls`属性の役割をそれぞれ答えなさい。

**正解:** alt属性は画像の代替テキスト（スクリーンリーダー向けの説明文など）を指定する。controls属性は再生・一時停止・音量調整などの操作コントロールを表示する。

**解説:** `alt`属性はアクセシビリティや画像非表示時の代替情報として重要であり、`controls`属性はユーザーがメディアを操作するためのUIを表示します。

---

## スライド文字起こし

### 3-1. ページの詳細構造を示す要素

#### P.1 今回の内容

・セマンティックHTMLとは
・セクショニング要素とは

#### P.2 ページの詳細構造を示す要素

【トピック】セマンティックHTMLとは
（セクショニング要素とは）

#### P.3 ページの詳細構造を示す要素 - セマンティックHTMLとは

セマンティックHTMLとは、HTML要素を意味や役割に応じて適切に使用し、Webページを論理的かつ明確に表現するHTMLを言います。

[図解] セマンティックHTMLによるページ構造の例：最上部に `<header>`、その下に `<nav>`、中央左に `<main>`（内部に `<article>` と `<section>`）、中央右に `<aside>`（内部に `<figure>` とその中の `<figcaption>`）、最下部に `<footer>` が配置されているレイアウト図。

【CHECK】
セマンティックHTMLにより、Webページは人間と機械の両方にとって理解しやすくなります。これは、アクセシビリティの向上や検索エンジンの最適化（SEO）につながります。

#### P.4 ページの詳細構造を示す要素 - セマンティックHTMLとは

セマンティックHTMLには、以下のようなメリットが挙げられます。
① 可読性の向上：文書全体の構造が一貫性を持ち、各要素の意味が分かりやすく表現されます。
② アクセシビリティ：スクリーンリーダーなどの支援技術において、文書が適切に解釈されます。
③ SEO（検索エンジン最適化）：検索エンジンが文書を適切に解析できるようになります。

```html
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

#### P.5 ページの詳細構造を示す要素

【トピック】セクショニング要素とは
（セマンティックHTMLとは）

#### P.6 ページの詳細構造を示す要素 - セクショニング要素とは

セクショニング要素は、HTML文書内のセクションを定義するための要素です。
コンテンツを意味的に構造化し、セマンティックHTMLを実現します。

| 要素 | 役割 |
| --- | --- |
| `<header>` | ページやセクションのヘッダーを定義します。 |
| `<nav>` | ナビゲーションリンクのセクションを定義します。 |
| `<article>` | 独立したコンテンツを表します。ブログやニュースを記載します。 |
| `<section>` | ページ内のセクションを表します。論理的に関連する内容をまとめるために使用されます。 |
| `<aside>` | サイドバーや引用などの補足情報を示します。 |
| `<footer>` | ページやセクションのフッターを定義します。 |
| `<main>` | 文書の主要なコンテンツを表します。 |
| `<h1>`〜`<h6>` | 見出しを表します。各セクションのタイトルを示します |
| `<figure>` | 画像や図表・キャプションを含むコンテンツをグループ化します。 |
| `<figcaption>` | `<figure>`要素に含まれるコンテンツの説明を記載します。 |

#### P.7 ページの詳細構造を示す要素 - セクショニング要素とは

以下は、セクショニング要素を用いたセマンティックHTMLの記述例です。（semantic.html 1〜15行目）

```html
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

#### P.8 ページの詳細構造を示す要素 - セクショニング要素とは

セクショニング要素を用いたセマンティックHTMLの記述例（続き：semantic.html 16〜31行目）

```html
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

#### P.9 ページの詳細構造を示す要素 - セクショニング要素とは

セクショニング要素を用いたセマンティックHTMLの記述例（続き：semantic.html 32〜47行目）

```html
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

#### P.10 ページの詳細構造を示す要素 - セクショニング要素とは

実行結果

[図解] ブラウザで `semantic.html` を表示した実行結果のスクリーンショット。CSSで指定した枠線によって、上から `header`、`main`（内部に1つ目の `section`、`h1`、`h2`、2つ目の `section` とその中の `article`・`nav`、`figure`）、`aside`、`footer` の各領域が入れ子構造のボックスとして視覚的に分かれて表示されている。

このように、各セクションは論理的に分割してブラウザに解釈されます。

#### P.11 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・セマンティックHTMLとは、HTML要素を意味や役割に応じて適切に使用し、Webページを論理的かつ明確に表現する方法です。
・セマンティックHTMLのメリットとして、可読性の向上・アクセシビリティの向上・SEO（検索エンジン最適化）が挙げられます。
・セクショニング要素は、文書のセクション（段落や章）を定義します。文書全体のアウトラインを形成するために使用される要素です。

### 3-2. メタ情報を示す要素・属性

#### P.12 今回の内容

・メタ情報とは
・代表的なメタ情報を示す要素・属性

#### P.13 メタ情報を示す要素・属性

【トピック】メタ情報とは
（代表的なメタ情報を示す要素・属性）

#### P.14 メタ情報を示す要素・属性 - メタ情報とは

メタ情報とは、直接表示はされませんが、Webページに関する情報や設定を提供するものです。
メタ情報は主に `<head>` 内に配置される要素や属性として定義されます。

メタ情報は、以下のような点において重要です。
① SEOへの影響
検索エンジンは、メタ情報を用いてページを適切にインデックス化します。
特に `<title>` や `<meta name="description">` はSEOの観点で重要です。
② ブラウザの動作制御
メタ情報は、ブラウザの動作を制御するために使用されます。
`<meta http-equiv="X-UA-Compatible" content="IE=edge">` は、ページが古いInternet Explorerの互換モードで表示されるのを防ぎます。
③ ソーシャルメディアでの共有
FacebookやXなどのソーシャルメディアでは、メタ情報を用いてページの表示が最適化されます。

#### P.15 メタ情報を示す要素・属性

【トピック】代表的なメタ情報を示す要素・属性
（メタ情報とは）

#### P.16 メタ情報を示す要素・属性 - 代表的なメタ情報を示す要素・属性

代表的なメタ情報を示す要素として、以下の6つの要素を確認します。

① meta要素
② title要素
③ link要素
④ style要素
⑤ script要素
⑥ base要素

#### P.17 メタ情報を示す要素・属性 - meta要素

① meta要素
ドキュメントのメタデータ（メタ情報）を定義するために使用されます。
meta要素でよく使用する属性は、以下の通りです。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| charset | 文字エンコーディング | UTF-8 | 一般的な文字エンコーディング |
| name | メタデータの名前 | description | ページ内容を説明 |
| name | メタデータの名前 | keywords | ページに関連するキーワード |
| name | メタデータの名前 | author | ページの作成者 |
| name | メタデータの名前 | viewport | 表示領域の設定 |
| content | メタデータの値 | テキスト | nameに従った値 |
| http-equiv | HTTPヘッダーの設定 | content-type | MIMEタイプと文字エンコーディング |
| http-equiv | HTTPヘッダーの設定 | refresh | ページのリロード・リダイレクト指定 |

#### P.18 メタ情報を示す要素・属性 - meta要素の使用例

■ meta要素の使用例（meta.html）

```html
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

#### P.19 メタ情報を示す要素・属性 - meta要素の実行結果

実行結果

[図解] ブラウザで `meta.html` を開くと最初は「メタ情報の表示」と表示されるが、`<meta http-equiv="refresh" content="5; url=https://example.com/">` の指定により、5秒後に自動的に `https://example.com`（Example Domain）へリダイレクトされる様子を示したスクリーンショット。

#### P.20 メタ情報を示す要素・属性 - title要素

② title要素
ブラウザのタブに表示され、検索エンジンの結果ページに使用されるタイトルを指定します。
title要素は、HTMLの仕様では通常属性を持ちません。

■ title要素の使用例（title.html）

```html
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

#### P.21 メタ情報を示す要素・属性 - title要素の実行結果

実行結果

[図解] ブラウザで `title.html` を開いたスクリーンショット。タブ部分に「サンプルタイトル」と表示され（赤枠で強調）、本文に「タイトルの表示」と表示されている。

ページのタイトルを「サンプルタイトル」に指定してします。
このタイトルはブラウザのタブに表示され、検索エンジンの結果にも表示されます。

#### P.22 メタ情報を示す要素・属性 - link要素

③ link要素
外部リソースへのリンクを指定する際に使用します。スタイルシートやアイコン指定に使用されます。
link要素でよく使用する属性は、以下の通りです。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| rel | リンクの種類 | stylesheet | 外部CSSスタイルシートを指定 |
| rel | リンクの種類 | icon | サイトのアイコンを指定 |
| href | リンク先のURL | URL | 内部パス・外部パスいずれも指定可能 |
| media | メディアタイプ | print | 印刷用スタイル |
| media | メディアタイプ | screen | スクリーンメディア用スタイル |
| hreflang | リンク先の言語 | ja | 日本語 |

#### P.23 メタ情報を示す要素・属性 - link要素の使用例

■ link要素の使用例（link.html）

```html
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

#### P.24 メタ情報を示す要素・属性 - link要素の実行結果

■ 実行結果

[図解] ブラウザで `link.html` を開いたスクリーンショット。タブに指定したファビコン画像と「ファビコンの表示例」が表示され、本文の「スタイルシートを適応」が斜体（イタリック）になっている。

ファビコンとして指定した画像が表示され、本文にはスタイルシートが適用されています。
ファビコンの画像は、fontawesomeというツールキットからダウンロードしています。
スタイルシートには、以下のようなp要素を斜体にする記述をしています。（link.css）

```html
p {
  font-style: italic;
}
```

#### P.25 メタ情報を示す要素・属性 - style要素

④ style要素
文書内にCSSスタイルを直接記述するために使用されます。
外部スタイルシートとは異なり、ページ内にインラインでCSSを記述します。
style要素でよく使用する属性は、以下の通りです。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| media | メディアタイプ | print | 印刷用スタイル |
| media | メディアタイプ | screen | スクリーンメディア用スタイル |

【LOOK】
link要素は、スタイルを外部ファイルとして管理します。
複数のHTMLファイルでスタイルシートを再利用するのに適しています。
style要素は、特定の部分にのみスタイルを追加する場合に便利ですが、あまり使用されません。

#### P.26 メタ情報を示す要素・属性 - style要素の使用例

■ style要素の使用例（style.html）

```html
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

#### P.27 メタ情報を示す要素・属性 - style要素の実行結果

実行結果

[図解] ブラウザで `style.html` を開いたスクリーンショット。「スタイル要素の確認」という段落の背景色がグレー（#cccccc）になっている。

内部スタイルシートを使用して、ページ内の段落要素にスタイルを適用しています。
`<style>`タグを使用して、すべての`<p>`要素に背景色を設定しています。ブラウザで表示される段落の背景がグレーになっています。
内部スタイルシートは、同じページ内の複数の要素にスタイルを一括して適用するのに便利です。

#### P.28 メタ情報を示す要素・属性 - script要素

⑤ script要素
JavaScriptコードの定義や外部JavaScriptファイルの読み込みに使用されます。
JavaScriptは、ウェブページの動的な動作を制御します。
script要素でよく使用する属性は、以下の通りです。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| src | リンク先のURL | URL | 内部パス・外部パスいずれも指定可能 |
| type | リンク先のMIMEタイプ | text/javascript | 通常 text/javascriptを使用 |
| async | 非同期ロードを指定 | 値なし | スクリプトのダウンロードを他のページの読み込みと並行して行う |

#### P.29 メタ情報を示す要素・属性 - script要素の使用例

■ script要素の使用例（script.html / script.js）

```html
<!DOCTYPE html>
<html>
<head>
  <script type="text/javascript" src="./common/js/script.js"></script>
</head>
<body> <p id="example">スクリプトの使用例</p> </body>
</html>
```

```html
document.addEventListener("DOMContentLoaded", function() {
  const paragraph = document.querySelector("p");
  paragraph.addEventListener("click", function() {
    alert("この段落がクリックされました！");
  });
});
```

#### P.30 メタ情報を示す要素・属性 - script要素の実行結果

実行結果

[図解] ブラウザで `script.html` を開き、表示された「スクリプトの使用例」を押下（クリック）すると、「このページの内容: この段落がクリックされました！」というアラートダイアログが表示される流れを示したスクリーンショット。

#### P.31 メタ情報を示す要素・属性 - base要素

⑥ base要素
HTML文書内で示す相対URLの基準となるURLを指定するために使用されます。
`<head>`セクションの中で1回だけ使用でき、ページ内のすべての相対URLの基準として設定されます。

base要素でよく使用する属性は、以下の通りです。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| href | URL | URL | ページ内で指定する相対URLの基準となる。 |

#### P.32 メタ情報を示す要素・属性 - base要素の使用例

■ base要素の使用例（base.html）

```html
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

#### P.33 メタ情報を示す要素・属性 - base要素の実行結果

実行結果

[図解] ブラウザで `base.html` を開き、「法人サービス」リンクを押下すると、`<base href="https://bookns.jp/" target="_blank">` の指定により、新しいタブで `https://bookns.jp/biz`（ブックネス法人サービス）が開かれる様子を示したスクリーンショット。

#### P.34 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・メタ情報とは、Webページに関する情報や設定を提供するための情報です。
・meta要素は、ドキュメントのメタデータ（メタ情報）を定義するために使用されます。
・title要素は、ブラウザのタブに表示され、検索エンジンに使用されるタイトルを指定します。
・link要素は、外部リソースへのリンクを指定する際に使用します。スタイルシートやアイコンの指定に使用されます。
・style要素は、文書内にCSSスタイルを直接記述するために使用されます。外部スタイルシートとは異なり、ページ内にインラインでCSSを記述します。
・script要素は、JavaScriptコードの定義や外部JavaScriptファイルの読み込みに使用されます。
・base要素は、HTML文書内でリンク（URL）の基準となるURLを指定するために使用されます。

### 3-3. テキスト・特定領域を示す要素・属性

#### P.35 今回の内容

・代表的なテキストを示す要素・属性
・代表的な特定領域を示す要素・属性

#### P.36 テキスト・特定領域を示す要素・属性

【トピック】代表的なテキストを示す要素・属性
（代表的な特定領域を示す要素・属性）

#### P.37 テキスト・特定領域を示す要素・属性 - 代表的なテキストを示す要素・属性

代表的なテキストを示す要素として、以下の5つの要素を確認します。

① p要素
② a要素
③ strong要素
④ em要素
⑤ u要素

#### P.38 テキスト・特定領域を示す要素・属性 - p要素

① p要素
p要素は、HTMLで段落を表す要素です。文書内でテキストを段落単位に分けるために使われます。

■ p要素の使用例（p.html）

```html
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

#### P.39 テキスト・特定領域を示す要素・属性 - p要素の実行結果

実行結果

[図解] ブラウザで `p.html` を表示したスクリーンショット。「p要素は段落を表します。」と「これは、別の段落です。」が上下に分かれて2つの段落として表示されている。

2つの段落に、それぞれ「p要素は段落を表します。」「これは、別の段落です。」と記述しています。
p要素は、ブロック要素の特徴を持ち合わせているので幅全体を占有します。

#### P.40 テキスト・特定領域を示す要素・属性 - a要素

② a要素
a要素はアンカータグ（リンク）を表す要素です。href属性で指定したURLにリンクします。

■ a要素の使用例（a.html）

```html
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

#### P.41 テキスト・特定領域を示す要素・属性 - a要素の実行結果

実行結果

[図解] ブラウザで `a.html` を開き、「Example.comへのリンクです。」のうちリンクになっている「Example.com」を押下すると、`https://www.example.com`（Example Domain）のページへ遷移する様子を示したスクリーンショット。

#### P.42 テキスト・特定領域を示す要素・属性 - strong要素

③ strong要素
strong要素は、テキストの一部を意味的に強調する要素です。強調された部分は太字で表示されます。

■ strong要素の使用例（strong.html）

```html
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

#### P.43 テキスト・特定領域を示す要素・属性 - strong要素の実行結果

実行結果

[図解] ブラウザで `strong.html` を表示したスクリーンショット。「警告」の後に続く「廊下は走らないでください！」が太字で表示されている。

ブラウザでは通常、`<strong>`で囲まれたテキストを太字で表示します。
これは、「視覚的な強調」ではなく「意味的な強調」を伝えるものです。
「視覚的な強調」を伝える目的で太字表示をする要素は、b要素があります。

#### P.44 テキスト・特定領域を示す要素・属性 - em要素

④ em要素
em要素は、テキストを意味的に強調する要素です。強調された部分は斜体で表示されます。

■ em要素の使用例（em.html）

```html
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

#### P.45 テキスト・特定領域を示す要素・属性 - em要素の実行結果

実行結果

[図解] ブラウザで `em.html` を表示したスクリーンショット。「em要素は、意味的な強調に使用されます。」のうち「意味的な強調」が斜体で表示されている。

ブラウザでは通常、`<em>`で囲まれたテキストを斜体で表示します。
これは、「視覚的な強調」ではなく「意味的な強調」を伝えるものです。
「視覚的な強調」を伝える目的で斜体表示をする要素は、i要素があります。

#### P.46 テキスト・特定領域を示す要素・属性 - u要素

⑤ u要素
u要素は、テキストに下線を引く要素です。

■ u要素の使用例（u.html）

```html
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

#### P.47 テキスト・特定領域を示す要素・属性 - u要素の実行結果

実行結果

[図解] ブラウザで `u.html` を表示したスクリーンショット。「この文では、特定の単語に下線を引いています。」のうち「下線」に下線が引かれて表示されている。

u要素は、元はテキストを視覚的に下線で強調するために使われていました。
HTML5では視覚的な強調を示すだけでなく、「特定の用語（外国語・スペルミス）」や「未確認用語や新用語」を示すために使用されます。

#### P.48 テキスト・特定領域を示す要素・属性 - テキストの文書構造・意味付けを強化するための要素

■ テキストの文書構造・意味付けを強化するための要素
以下の要素は、テキストのセマンティクスをより明確にするために使用されます。

| 要素 | 用途 | 説明 |
| --- | --- | --- |
| `<mark>` | テキストのハイライト | 重要な部分や検索で一致した部分を強調します。 |
| `<small>` | 小さなテキスト表示 | コピーライトなどの補足情報や注釈を小さく表示します。 |
| `<sup>` | 上付き文字 | 数式や化学式などで上付き文字を表示します。 |
| `<sub>` | 下付き文字 | 数式や化学式などで下付き文字を表示します。 |
| `<ruby>` | ふりがなや注釈 | テキストにふりがなや注釈を付けるために使用します。 |
| `<rt>` | ルビテキスト | `<ruby>`要素の中で、ルビ（ふりがな）を指定します。 |
| `<rtc>` | ルビテキストのグループ化 | 複数のルビテキストをグループ化するために使用します。 |

#### P.49 テキスト・特定領域を示す要素・属性 - テキストの文書構造・意味付けを強化するための要素②

■ テキストの文書構造・意味付けを強化するための要素②

| 要素 | 用途 | 説明 |
| --- | --- | --- |
| `<time>` | 日付や時刻 | 日付や時刻を機械で読み取り可能な形式で示す要素です。 |
| `<ins>` | 追加された部分 | 文書に追加された部分を示すために使用します。 |
| `<del>` | 削除された部分 | 文書から削除された部分を示すために使用します。 |
| `<cite>` | 作品のタイトル | 書籍・映画などの作品タイトルを示すために使用します。 |
| `<q>` | 短い引用 | 短い引用文を示す要素で、通常は引用符で囲まれます。 |
| `<blockquote>` | 長い引用 | 長い引用文を示す要素で、段落として扱われます。 |
| `<code>` | ソースコード | プログラムのソースコードを示すための要素です。 |
| `<pre>` | 整形済みテキスト | ソースコードをフォーマットを保持して表示します。 |

#### P.50 テキスト・特定領域を示す要素・属性

【トピック】代表的な特定領域を示す要素・属性
（代表的なテキストを示す要素・属性）

#### P.51 テキスト・特定領域を示す要素・属性 - 代表的な特定領域を示す要素・属性

代表的な特定領域を示す要素として、以下の4つの要素を確認します。

① div要素
② span要素
③ br要素
④ hr要素

#### P.52 テキスト・特定領域を示す要素・属性 - div要素

① div要素
div要素は、セクションやブロックを作成するブロック要素です。
スタイルやスクリプトを適用するために使用されます。

■ div要素の使用例（div.html）

```html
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

#### P.53 テキスト・特定領域を示す要素・属性 - div要素の実行結果

実行結果

[図解] ブラウザで `div.html` を表示したスクリーンショット。「この部分はdiv要素で囲まれています。」のブロック全体が画面幅いっぱいに黄色の背景色で表示されている。

div要素はブロック要素であり、通常は幅いっぱいに広がり、配置されます。
このコードでは、`class="content"`が指定された`<div>`要素を使って、特定のテキストをブロックとして表示しています。
`.content`クラスに、`background-color: yellow;`のスタイルが適用することで、`<div>`の背景を黄色に指定しています。

#### P.54 テキスト・特定領域を示す要素・属性 - span要素

② span要素
span要素は、特定のテキスト部分を囲むインライン要素です。
スタイルやスクリプトを適用するために使用されます。

■ span要素の使用例（span.html）

```html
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

#### P.55 テキスト・特定領域を示す要素・属性 - span要素の実行結果

実行結果

[図解] ブラウザで `span.html` を表示したスクリーンショット。「この文の一部を強調表示しています。」のうち「強調表示」だけが赤色・太字で同じ行内に表示されている。

span要素はインライン要素なので、周囲のテキストと同じ行に表示され、別の行に移動しません。
ページレイアウトに影響を与えず、特定のテキストに対してだけスタイルを変更することができます。
span要素はテキストの部分的なスタイル適用や操作に便利です。

#### P.56 テキスト・特定領域を示す要素・属性 - br要素

③ br要素
br要素は、テキストの途中で改行を挿入する要素です。

■ br要素の使用例（br.html）

```html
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

#### P.57 テキスト・特定領域を示す要素・属性 - br要素の実行結果

実行結果

[図解] ブラウザで `br.html` を表示したスクリーンショット。「br要素は」の後に改行され、次の行に「テキストの途中で改行を挿入します」と表示されている。

br要素を使用して、テキストに改行を挿入しています。

#### P.58 テキスト・特定領域を示す要素・属性 - hr要素

④ hr要素
hr要素は、コンテンツの区切りを視覚的に示す水平線を挿入する要素です。

■ hr要素の使用例（hr.html）

```html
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

#### P.59 テキスト・特定領域を示す要素・属性 - hr要素の実行結果

実行結果

[図解] ブラウザで `hr.html` を表示したスクリーンショット。「記事1: テクノロジーの進化」と「記事2: 環境問題について」の間に水平線が引かれている。

hr要素を使用して、異なるセクション（記事）の間に視覚的な区切りを挿入しています。
hr要素は、内容の区切りや意味的な分割を示すために使用される要素であり、文書内の異なるセクションを視覚的に分けるのに役立ちます。

#### P.60 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・p要素は、HTMLで段落を表す要素です。文書内でテキストを段落単位に分けるために使われます。
・a要素はアンカータグ（リンク）です。href属性で指定したURLにリンクします。
・strong要素やem要素は、テキストの一部を意味的に強調するために使用されています。
・u要素は、テキストに下線を引くために使用されます。
・div要素は、セクションやブロックを作成し、スタイルやスクリプトを適用する際に使用されます。
・span要素は、特定のテキスト部分を囲みスタイルやスクリプトを適用する際に使用されます。
・br要素は、テキストの途中で改行を挿入するために使用します。
・hr要素は、コンテンツの区切りを視覚的に示すために使用される、水平線を挿入します。

### 3-4. リストを示す要素・属性

#### P.61 今回の内容

・代表的なリストを示す要素・属性

#### P.62 リストを示す要素・属性 - 代表的なリストを示す要素・属性

代表的なリストを示す要素として、以下の6つの要素を確認します。

① li要素
② ul要素
③ ol要素
④ dl要素
⑤ dt要素
⑥ dd要素

#### P.63 リストを示す要素・属性 - li要素

① li要素
リストの各項目を示すための要素です。ul要素やol要素の内部で使用されます。

li要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| value | リスト番号を変更 | 任意の番号 | ol要素内の特定項目の表示番号を指定 |

#### P.64 リストを示す要素・属性 - li要素の使用例

■ li要素の使用例（li.html）

```html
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

#### P.65 リストを示す要素・属性 - li要素の実行結果

実行結果

[図解] ブラウザで `li.html` を表示したスクリーンショット。「1. アイテム1」「10. アイテム10」「11. アイテム11」と番号が飛んで連番表示されている。

順序付きリスト（ol要素）内でli要素のvalue属性を使用して、特定項目の番号を指定しています。
通常のリスト番号の流れを変えたい場合や、特定の番号からリストを開始したい場合に役立ちます。
この例では、2番目のリスト項目が「10」として表示され、その後の項目は「11」と続きます。

#### P.66 リストを示す要素・属性 - ul要素

② ul要素
順序のないリストを作成するための要素です。各リスト項目は通常、箇条書きとして表示されます。

ul要素ではtype属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| type | リストの項目記号 | disc | 黒い丸（デフォルト） |
| type | リストの項目記号 | circle | 白い丸 |
| type | リストの項目記号 | square | 四角 |

#### P.67 リストを示す要素・属性 - ul要素の使用例

■ ul要素の使用例（ul.html）

```html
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

#### P.68 リストを示す要素・属性 - ul要素の実行結果

実行結果

[図解] ブラウザで `ul.html` を表示したスクリーンショット。「白円のマーカー」の下に、白い丸のマーカー付きで「リンゴ」「オレンジ」が表示されている。

ul要素のtype属性を使用して無順序リストのマーカーにスタイルを指定しています。
`type="circle"`により、リストの各項目の前に白い円のマーカーが表示されます。

#### P.69 リストを示す要素・属性 - ol要素

③ ol要素
順序のあるリストを作成するための要素です。各リスト項目には番号が付けられます。

ol要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| type | リストの項目記号 | 1 | 数字（デフォルト） |
| type | リストの項目記号 | A | 大文字アルファベット |
| type | リストの項目記号 | a | 小文字アルファベット |
| start | リストの開始番号 | 任意の番号 | 指定した番号からリストが開始します。 |
| reversed | リストの逆順指定 | 値なし | リスト番号が逆順になります。 |

#### P.70 リストを示す要素・属性 - ol要素の使用例

■ ol要素の使用例（ol.html）

```html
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

#### P.71 リストを示す要素・属性 - ol要素の実行結果

実行結果

[図解] ブラウザで `ol.html` を表示したスクリーンショット。「リストの逆順指定」の下に「2. アイテム1」「1. アイテム2」と逆順の番号で表示されている。

ol要素にreversed属性を使用して、リストの番号を逆順で表示しています。
デフォルトではリストは1から始まりますが、reversed属性を追加することで、リストの最後の項目から番号が付きます。
ol要素は、順序が重要な場合に役立ちます。

#### P.72 リストを示す要素・属性 - dl・dt・dd要素

④ dl要素
用語の説明リストを作成するための要素です。
⑤ dt要素
dl要素内で説明される用語を指定する要素です。
⑤ dd要素
dl要素内で用語の説明を記載する要素です。

【CHECK】
ul要素は、順序が重要でないリスト化（チェックリストなど）に適しています。
ol要素は、情報を順序立ててリスト化する必要がある場合（ランキングなど）に適しています。
dl要素は、用語とその説明・質問と回答のようにペアで情報を表示する場合に使用します。

#### P.73 リストを示す要素・属性 - dl・dt・dd要素の使用例

■ dl・dt・dd要素の使用例（dl_dt_dd.html）

```html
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

#### P.74 リストを示す要素・属性 - dl・dt・dd要素の実行結果

実行結果

[図解] ブラウザで `dl_dt_dd.html` を表示したスクリーンショット。「野球」「サッカー」が左揃えで表示され、それぞれの説明文が字下げ（インデント）されて表示されている。

dl要素（説明リスト）を使用して、用語とその定義のペアを作成しています。
dt要素は用語を定義し、dd要素はその用語の説明を提供します。
このような説明リストは、用語集やFAQなどで役立ちます。

#### P.75 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・ul要素は、順序のないリストを作成するための要素です。各リスト項目は通常、箇条書きとして表示されます。
・ol要素は、順序のあるリストを作成するための要素です。各リスト項目には番号が付けられます。
・li要素は、リストの各項目を示すための要素です。ul要素やol要素の内部で使用します。
・dl要素は、用語の説明リストを作成するための要素です。
・dt要素は、dl要素内で説明される用語を指定する要素です。
・dd要素は、dl要素内で用語の説明を記載する要素です。

### 3-5. テーブルを示す要素・属性

#### P.76 今回の内容

・代表的なテーブルを示す要素・属性

#### P.77 テーブルを示す要素・属性 - 代表的なテーブルを示す要素・属性

代表的なテーブルを示す要素として、以下の7つの要素を確認します。

① table要素
② tr要素
③ th要素
④ td要素
⑤ thead要素
⑥ tbody要素
⑦ tfoot要素

#### P.78 テーブルを示す要素・属性 - table・tr・th・td要素

① table要素：テーブル全体を定義する要素です。
② tr要素：テーブルの各行を定義する要素です。
③ th要素：テーブルのヘッダーセルを定義する要素です。
④ td要素：テーブルのデータセルを定義する要素です。

table要素では、以下の属性をよく指定します。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| width | 画像の表示幅 | px・% | pxはデバイスのピクセル密度に依存する相対単位。%は親要素に対する相対単位。 |
| height | 画像の高さ | px・% | pxはデバイスのピクセル密度に依存する相対単位。%は親要素に対する相対単位。 |

tr要素・td要素では、以下の属性をよく指定します。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| colspan | 水平方向の結合を指定 | 任意の数値 | 指定した数分のセルを水平方向に結合 |
| rowspan | 垂直方向の結合を指定 | 任意の数値 | 指定した数分のセルを垂直方向に結合 |

#### P.79 テーブルを示す要素・属性 - colspanとrowspan

colspan と rowspan は、セルを複数の列または行にまたがって結合するために使用されます。

[図解] `colspan` と `rowspan` を使用しない場合（2列×3行の均一な表）と、使用する場合（1行目が2列に結合され、2・3行目の右列が2行に結合された表）のレイアウト比較図。

```html
<table>
  <tr> <th></th> <th></th> <th></th> </tr>
  <tr> <th></th> <th></th> <th></th> </tr>
</table>
```

```html
<table>
  <tr> <th colspan="2"></th> </tr>
  <tr> <td></td> <td rowspan="2"></td> </tr>
  <tr> <td></td> </tr>
</table>
```

#### P.80 テーブルを示す要素・属性 - table要素の使用例

■ table要素の使用例（table.html）

```html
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

#### P.81 テーブルを示す要素・属性 - table要素の実行結果

実行結果

[図解] ブラウザで `table.html` を表示したスクリーンショット。1行目の「商品一覧」が3列に結合され、2行目に「商品名」「カテゴリ」「価格」、3〜4行目に「リンゴ・果物」「なす・野菜」が並び、価格の「150円」が2行に結合されて表示されている。

`<table>`要素を使って商品一覧の表を作成しています。
colspanとrowspanを使用して、セルの結合を行っています。
`colspan="3"`の指定により、「商品一覧」のセルが3つの列にまたがるように設定し、`rowspan="2"`の指定により、「150円」のセルが2行にまたがるように設定しています。

#### P.82 テーブルを示す要素・属性 - thead・tbody・tfoot要素

⑤ thead要素
テーブルのヘッダーを定義する要素です。
⑥ tbody要素
テーブルのボディを定義する要素です。
⑦ tfoot要素
テーブルのフッターを定義する要素です。

thead要素・tbody要素・tfoot要素を指定するメリットには、以下の点が挙げられます。
・詳細な意味付け
テーブルがヘッダー・データ・フッターの3つに論理的に分割され、より詳しく意味付けられます。
・視覚的なカスタマイズ
各部分に異なるスタイルを適用することで、テーブルの見た目をカスタマイズできます。
・アクセシビリティの向上
スクリーンリーダーがテーブルの構造をより正確に認識できます。

#### P.83 テーブルを示す要素・属性 - thead・tbody・tfoot要素の使用例

■ thead・tbody・tfoot要素の使用例（thead_tbody_tfoot.html）

```html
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

#### P.84 テーブルを示す要素・属性 - thead・tbody・tfoot要素の実行結果

実行結果

[図解] ブラウザで `thead_tbody_tfoot.html` を表示したスクリーンショット。ヘッダー行（製品名・カテゴリ・価格）が薄緑色（#90EE90）、データ行（リンゴ・果物・150円）が白背景、フッター行（合計・150円）が水色（#ADD8E6）で表示されている。

thead要素・tbody要素・tfoot要素を使用することで、HTMLの意味論的な構造が向上します。
今回は、視覚的にも区別がしやすいようにヘッダー・フッターに異なる背景色を指定していますが、それがなくとも、スクリーンリーダーや検索エンジンはテーブルの内容を正確に理解できます。

#### P.85 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・table要素は、テーブル全体を定義します。
・tr要素・th要素・td要素は、テーブルの行・ヘッダーセル・データセルを定義します。
・thead要素・tbody要素・tfoot要素は、テーブルヘッダー・ボディ・フッターを定義します。

### 3-6. フォームを示す要素・属性

#### P.86 今回の内容

・代表的なフォームを示す要素・属性

#### P.87 フォームを示す要素・属性 - 代表的なフォームを示す要素・属性

代表的なフォームを示す要素として、以下の6つの要素を確認します。

① form要素
② label要素
③ input要素
④ select要素
⑤ textarea要素
⑥ button要素

#### P.88 フォームを示す要素・属性 - form要素

① form要素
フォーム全体を囲むための要素です。
action属性でフォームデータの送信先のURLを指定し、method属性で送信方法を指定します。
form要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値 | 意味 |
| --- | --- | --- | --- |
| action | データ送信先のURL | URL | 内部パス・外部パスいずれも指定可能 |
| method | データ送信方法（HTTPメソッド） | GET | データをURLのクエリパラメータとして送信 |
| method | データ送信方法（HTTPメソッド） | POST | データをHTTPリクエストのボディとして送信 |
| enctype | データ形式 | application/x-www-form-urlencoded | 通常のフォーム送信（デフォルト） |
| enctype | データ形式 | multipart/form-data | ファイルアップロード時に使用 |

#### P.89 フォームを示す要素・属性 - label要素

② label要素
フォームの入力要素にラベルを提供します。
for属性を使用して、ラベルが関連付けられている入力要素のidを指定します。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| for | フォームとの連携 | 関連付けるフォームのid属性 | label要素のクリック時、指定されたフォームが自動フォーカスされる。 |

[図解] 「性別: ◉ 男性 ○ 女性」というラジオボタンの表示例。

上記の例では、「男性」「女性」というテキストは、label要素に囲まれています。
labelのfor属性に、関連させる入力フォームのid属性を指定しています。
これにより、「男性」「女性」のクリックでも各ラジオボタンを選択できます。

```html
<input type="radio" id="male" >
<label for="male">男性</label>
<input type="radio" id="female" >
<label for="female">女性</label>
```

#### P.90 フォームを示す要素・属性 - form要素とlabel要素の使用例

■ form要素とlabel要素の使用例（form.html）

```html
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

#### P.91 フォームを示す要素・属性 - form要素とlabel要素の実行結果

遷移先ファイル（form_next.html）と実行結果

[図解] ブラウザで `form.html`（名前入力欄と送信ボタン）から送信すると、`form_next.html`（「これはform_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

入力された名前のデータがGETメソッドを使用してform_next.htmlに送信されます。
GETメソッドでは、入力データをクエリパラメータとしてURLに含めて送信します。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはform_next.htmlです。</p>
</body>
</html>
```

#### P.92 フォームを示す要素・属性 - input要素

③ input要素
ユーザーがデータを入力するための基本的な要素です。type属性で入力の種類を指定します。
input要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値 | 意味 |
| --- | --- | --- | --- |
| type | 入力の種類 | text | テキスト入力（デフォルト） |
| type | 入力の種類 | password | パスワード入力（入力がマスキングされる） |
| type | 入力の種類 | email | メールアドレス入力 |
| type | 入力の種類 | submit | フォームを送信するためのボタン。 |
| type | 入力の種類 | hidden | ユーザーには表示されない隠しフィールド。 |
| type | 入力の種類 | checkbox | チェックボックス |
| type | 入力の種類 | radio | ラジオボタン |
| name | 入力フィールド名 | 名前 | 入力フィールドに名前を付けます。 |
| value | 初期値 | 任意の値 | 入力フィールドが読み込み時、表示されます。 |
| placeholder | プレースホルダー | 任意の値 | 入力内容のヒントを提供します。 |

#### P.93 フォームを示す要素・属性 - input要素の使用例①

■ input要素の使用例①（input1.html）

```html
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

#### P.94 フォームを示す要素・属性 - input要素の使用例① 実行結果

遷移先ファイル（input1_next.html）と実行結果

[図解] ブラウザで `input1.html`（プレースホルダー「太郎」入りの名前欄とパスワード欄・送信ボタン）から送信すると、`input1_next.html`（「これはinput1_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

入力された名前とパスワードのデータがPOSTメソッドを使用してinput1_next.htmlに送信されます。
POSTメソッドでは、入力データをHTTPリクエストのボディに含めて送信します。
（開発者ツールの「ネットワーク」タブで確認できます。）

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはinput1_next.htmlです。</p>
</body>
</html>
```

#### P.95 フォームを示す要素・属性 - input要素の使用例②

■ input要素の使用例②（input2.html）

```html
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

#### P.96 フォームを示す要素・属性 - input要素の使用例② 実行結果

遷移先ファイル（input2_next.html）と実行結果

[図解] ブラウザで `input2.html`（性別：○男性 ○女性 のラジオボタンと送信ボタン）から送信すると、`input2_next.html`（「これはinput2_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

ラジオボタンは、同じ名前属性（`name="gender"`）を持つ複数のボタンから、1つだけ選択させたい場合に使用します。男性・女性のいずれか一方のみ選択可能です。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはinput2_next.htmlです。</p>
</body>
</html>
```

#### P.97 フォームを示す要素・属性 - input要素の使用例③

■ input要素の使用例③（input3.html）

```html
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

#### P.98 フォームを示す要素・属性 - input要素の使用例③ 実行結果

遷移先ファイル（input3_next.html）と実行結果

[図解] ブラウザで `input3.html`（趣味：☑読書 ☑スポーツ のチェックボックスと送信ボタン）から送信すると、`input3_next.html`（「これはinput3_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

チェックボックスは、同じ名前属性（`name="hobby"`）を持つ複数の選択肢をユーザーに提示して、1つまたは複数を選択させたい場合に使用します。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはinput3_next.htmlです。</p>
</body>
</html>
```

#### P.99 フォームを示す要素・属性 - select要素

④ select要素
ドロップダウンリストを作成するための要素です。option要素によって、選択肢を指定します。

select要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| multiple | 複数選択の許可 | 値なし | 複数の選択肢の同時選択を許可します。 |
| size | 表示される行数を指定 | 任意の数値 | リストで表示される行数を指定します。 |
| required | 必須項目 | 値なし | 値が必須の入力フィールドを指定します。 |

#### P.100 フォームを示す要素・属性 - select要素の使用例

■ select要素の使用例（select.html）

```html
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

#### P.101 フォームを示す要素・属性 - select要素の実行結果

遷移先ファイル（select_next.html）と実行結果

[図解] ブラウザで `select.html`（初期選択が「日本」のドロップダウンリストと送信ボタン）から送信すると、`select_next.html`（「これはselect_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

select要素を使用し、ドロップダウンリストを生成しています。
selected属性が`value="JP"`のoption要素に指定されているため、初期表示で「日本」が選択されます。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはselect_next.htmlです。</p>
</body>
</html>
```

#### P.102 フォームを示す要素・属性 - textarea要素

⑤ textarea要素
複数行のテキスト入力フィールドを提供する要素です。
コメントやフィードバックを収集するのに適しています。

textarea要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| rows | 行数を指定 | 任意の数値 | 初期表示の高さを設定します。 |
| cols | 幅（文字数）を指定 | 任意の数値 | 初期表示の幅を設定します。 |
| placeholder | プレースホルダー | 任意の値 | 入力内容のヒントを提供します。 |

#### P.103 フォームを示す要素・属性 - textarea要素の使用例

■ textarea要素の使用例（textarea.html）

```html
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

#### P.104 フォームを示す要素・属性 - textarea要素の実行結果

遷移先ファイル（textarea_next.html）と実行結果

[図解] ブラウザで `textarea.html`（「複数行の入力が可能」と初期表示された3行×50文字幅のテキストエリアと送信ボタン）から送信すると、`textarea_next.html`（「これはtextarea_next.htmlです。」）へ遷移する様子を示したスクリーンショット。

textarea要素を使用し、入力フォームを作成しています。
`cols="50" rows="3"`の指定により、テキストエリアは3行の高さと50文字の幅で表示されます。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはtextarea_next.htmlです。</p>
</body>
</html>
```

#### P.105 フォームを示す要素・属性 - button要素

⑥ button要素
ボタンを作成する要素です。
type属性をsubmitに設定すると、フォームの送信ボタンとして機能します。

button要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値の例 | 意味 |
| --- | --- | --- | --- |
| type | 入力の種類 | submit | フォームの内容をサーバーに送信 |
| type | 入力の種類 | reset | フォームの内容をリセット（クリア） |
| type | 入力の種類 | button | JavaScriptでアクションを指定 |
| onclick | 実行コード | JavaScriptコード | JavaScriptコードを実行 |

#### P.106 フォームを示す要素・属性 - button要素の使用例

■ button要素の使用例（button.html）

```html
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

#### P.107 フォームを示す要素・属性 - button要素の実行結果

遷移先ファイル（button_next.html）と実行結果

[図解] ブラウザで `button.html`（テキスト入力欄「あああ」、送信ボタン、リセットボタン）を表示し、「送信」を押下すると `button_next.html` へ遷移、「リセット」を押下すると入力欄が空にクリアされる様子を示したスクリーンショット。

送信を押下でbutton_next.htmlに遷移、リセットを押下で入力欄がクリアされます。

```html
<!DOCTYPE html>
<html>
<body>
  <p>これはbutton_next.htmlです。</p>
</body>
</html>
```

#### P.108 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・form要素は、フォーム全体を囲むための要素です。action属性でフォーム送信先のURLを指定し、method属性で送信方法を指定します。
・label要素は、フォームの入力要素にラベルを提供します。for属性を使用して、ラベルが関連付けられている入力要素のidを指定します。
・input要素は、ユーザーがデータを入力するための基本的な要素です。type属性で入力の種類を指定します。
・select要素は、ドロップダウンリストを作成するための要素です。option要素を使用して、選択肢を指定します。
・textarea要素は、複数行のテキスト入力フィールドを提供します。
・button要素は、ボタンを作成する要素です。type属性をsubmitに設定すると、フォームの送信ボタンとして機能します。

### 3-7. 画像・動画・音声を示す要素・属性

#### P.109 今回の内容

・代表的な画像・動画・音声を示す要素・属性

#### P.110 画像・動画・音声を示す要素・属性 - 代表的な画像・動画・音声を示す要素・属性

代表的な画像・動画・音声を示す要素として、以下の3つの要素を確認します。

① img要素
② video要素
③ audio要素

#### P.111 画像・動画・音声を示す要素・属性 - img要素

① img要素
ウェブページに画像を表示する要素です。

img要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値 | 意味 |
| --- | --- | --- | --- |
| src | 画像ファイルのURL | URL | 内部パス・外部パスいずれも指定可能 |
| alt | 画像の代替テキスト | 説明文 | スクリーンリーダーを使用するユーザ向けの説明 |
| width | 画像の表示幅 | pxや% | pxは絶対単位。%は親要素に対する相対単位。 |
| height | 画像の高さ | pxや% | pxは絶対単位。%は親要素に対する相対単位。 |

#### P.112 画像・動画・音声を示す要素・属性 - img要素の使用例

■ img要素の使用例（image.html）

```html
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

#### P.113 画像・動画・音声を示す要素・属性 - img要素の実行結果

■ 実行結果

[図解] ブラウザで `image.html` を表示したスクリーンショット。同じ猫の画像が2つ横に並んでおり、左は幅300px・高さ200pxの固定サイズ、右は親要素に対して幅50%・高さ50%の相対サイズで表示されている。

1つ目の画像は、width属性とheight属性により、幅300ピクセル高さ200ピクセルに固定しています。
2つ目の画像は、幅と高さを50%で指定しています。これは、親要素のサイズに対して50%のサイズで画像を表示することを意味します。親要素が変わると、画像の表示サイズも変わります。

#### P.114 画像・動画・音声を示す要素・属性 - HTMLで表示できる画像の種類

■ HTMLで表示できる画像の種類
HTMLでは、様々な種類の画像フォーマットを使用してWebページをより魅力的にできます。

| 種類 | 拡張子 | 説明 |
| --- | --- | --- |
| JPEG | .jpg / .jpeg | 写真やリアルな画像の表示に適しています。画質が若干劣化する「非可逆圧縮」を使用します。 |
| PNG | .png | 透明背景をサポートしています。画質が劣化しない「可逆圧縮」を使用します。 |
| GIF | .gif | 最大256色のパレットを使用します。アニメーションやシンプルな画像に適しています。 |
| SVG | .svg | XMLベースのベクター画像フォーマットです。アイコンやロゴの表示に適しています。 |
| WebP | .webp | Googleが開発した画像フォーマットです。JPEGやPNGよりも優れた圧縮率を提供します。 |
| AVIF | .avif | JPEGやWebPより優れた圧縮率と画質を提供します。静止画とアニメーションの両方をサポートしています。 |

SVGは、W3Cにより開発された、XMLベースの画像フォーマットです。
（SVG要素を使用して、直接HTMLに埋め込むことができます。）

#### P.115 画像・動画・音声を示す要素・属性 - video要素

② video要素
ウェブページに動画を埋め込む要素です。

video要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値 | 意味 |
| --- | --- | --- | --- |
| src | 動画ファイルのURL | URL | 動画ファイルのURLを指定 |
| controls | コントロール表示 | 値なし | 再生・一時停止・音量調整などが可能 |
| autoplay | 自動再生 | 値なし | ページ読み込み時に自動で再生を開始します。 |
| loop | 繰り返し再生 | 値なし | 動画を繰り返し再生します。 |
| muted | ミュート | 値なし | 音声をミュート（消音）にします。 |
| width | 動画の表示幅 | pxや% | pxは絶対単位。%は、親要素に対する相対単位。 |
| height | 動画の高さ | pxや% | pxは絶対単位。%は、親要素に対する相対単位。 |

#### P.116 画像・動画・音声を示す要素・属性 - video要素の使用例

■ video要素の使用例（video.html）

```html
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

#### P.117 画像・動画・音声を示す要素・属性 - video要素の実行結果

■ 実行結果

[図解] ブラウザで `video.html` を表示したスクリーンショット。幅640px・高さ360pxの動画プレイヤー（子犬の映像）が表示され、下部に再生ボタン・シークバー・音量・全画面などのコントロールが表示されている。

src属性で動画ファイルの相対パスを指定し、controls属性を使用してコントロールを表示しています。
動画の表示幅と高さは、width属性とheight属性によりピクセル単位で指定されています。
この例では、幅を640ピクセル、高さを360ピクセルに設定しています。

#### P.118 画像・動画・音声を示す要素・属性 - audio要素

③ audio要素
ウェブページに音声を埋め込む要素です。

audio要素では、以下の属性がよく指定されます。

| 属性名 | 内容 | 指定する値 | 意味 |
| --- | --- | --- | --- |
| src | 動画ファイルのURL | URL | 音声ファイルのURLを指定 |
| controls | コントロール表示 | 値なし | 再生・一時停止・音量調整などが可能 |
| autoplay | 自動再生 | 値なし | ページ読み込み時に自動で再生を開始します。 |
| loop | 繰り返し再生 | 値なし | 音声を繰り返し再生します。 |
| muted | ミュート | 値なし | 音声をミュート（消音）にします。 |

#### P.119 画像・動画・音声を示す要素・属性 - audio要素の使用例

■ audio要素の使用例（audio.html）

```html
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

#### P.120 画像・動画・音声を示す要素・属性 - audio要素の実行結果

■ 実行結果

[図解] ブラウザで `audio.html` を表示したスクリーンショット。ブラウザ標準の音声プレイヤー（再生ボタン、再生時間・シークバー、音量アイコン、メニュー）が表示されている。

src属性で音声ファイルのURLを指定し、controls属性を使用して再生コントロールを表示しています。

#### P.121 画像・動画・音声を示す要素・属性 - HTMLで使用できる動画・音声の種類

■ HTMLで使用できる動画の種類

| 種類 | 拡張子 | 説明 |
| --- | --- | --- |
| MP4 | .mp4 | 広く普及している動画フォーマットです。高画質でありながら、圧縮率が高いです。 |
| WebM | .webm | Googleが開発したオープンソースの動画フォーマットです。 |
| OGG | .ogv | オープンソースの動画フォーマットです。古いブラウザではサポートされていないことがあります。 |

■ HTMLで使用できる音声の種類

| 種類 | 拡張子 | 説明 |
| --- | --- | --- |
| MP3 | .mp3 | 広く普及している音声フォーマットです。圧縮率が高く、ファイルサイズが小さいです。 |
| WAV | .wav | 無圧縮の音声フォーマットで、音質が非常に高いです。ファイルサイズが大きいため、効果音のような短い音声向きです。 |
| OGG | .ogg | オープンソースの音声フォーマットで、自由に使用できます。ファイルサイズが小さく、品質が高いのが特徴です。 |

#### P.122 今回のまとめ

今回のまとめです。以下のポイントを押さえておきましょう。

・img要素は、ウェブページに画像を表示するために使用します。
・video要素は、ウェブページに動画を埋め込むために使用します。
・audio要素は、ウェブページに音声を埋め込むために使用します。

