# HTML/CSS講座 基礎 確認問題

> [📚 総合目次](../README.md)
- 収録単元: 11 単元 ／ 問題数: **63 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 1. Webシステムの概要/環境構築（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/01-web-system-overview-and-setup.md) ｜ [📄 テキスト](../text/html-css-basics/01-web-system-overview-and-setup.md)

### 問1（通し #1）【選択】

HTTPリクエストメッセージの冒頭にある「リクエストライン」を構成する3つの要素の組み合わせとして正しいものはどれか？

- A. メソッド・リクエストURI・HTTPバージョン
- B. HTTPバージョン・ステータスコード・ステータスメッセージ
- C. ヘッダー・空行・リクエストボディ
- D. プロトコル・ドメイン名・クエリパラメータ

<details><summary>答えと解説</summary>

**答え:** A. メソッド・リクエストURI・HTTPバージョン

リクエストラインはメソッド（GET/POST等）、リクエストURI、HTTPバージョンで構成されます。Bはレスポンスのステータスラインの構成です。

</details>

### 問2（通し #2）【選択】

HTTPステータスコードのうち、「リクエストしたリソースがサーバー上に存在しない」ことを示すものはどれか？

- A. 200 OK
- B. 301 Moved Permanently
- C. 403 Forbidden
- D. 404 Not Found

<details><summary>答えと解説</summary>

**答え:** D. 404 Not Found

404 Not Foundはクライアントエラー（4xx）の一種で、指定されたリソースがサーバー上に存在しないことを表します。403はアクセス権限なしです。

</details>

### 問3（通し #3）【穴埋め】

URL `https://www.example.com/path/to/resource?query=param#fragment` のうち、`#fragment` の部分はページ内の特定の位置を指す [ ____ ] と呼ばれる。

<details><summary>答えと解説</summary>

**答え:** フラグメント識別子

`#` から始まる部分はフラグメント識別子と呼ばれ、ページ内の特定の位置を指し示します。

</details>

### 問4（通し #4）【選択】

VS Codeの拡張機能のうち、HTMLタグを編集する際に開始タグと終了タグの両方を自動的に変更してくれるものはどれか？

- A. Live Server
- B. Prettier
- C. Auto Rename Tag
- D. Emmet

<details><summary>答えと解説</summary>

**答え:** C. Auto Rename Tag

Auto Rename Tagは開始タグ・終了タグの片方を編集するともう片方も自動で書き換えてくれる拡張機能です。

</details>

### 問5（通し #5）【穴埋め】

ブラウザの開発者ツールで、HTMLやCSSの構造を確認・編集できるタブは [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** Elements

Elements（要素）タブではHTMLやCSSの構造を確認・編集できます。ConsoleはJSログ、Networkはリソース読み込み状況を確認します。

</details>

## 2-1. HTMLとは（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-01-what-is-html.md) ｜ [📄 テキスト](../text/html-css-basics/02-01-what-is-html.md)

### 問1（通し #6）【穴埋め】

HTML5文書の先頭に記述するドキュメントタイプ宣言は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** <!DOCTYPE html>

HTML5では `<!DOCTYPE html>` と簡潔に記述します。これによりブラウザが適切なレンダリングモードを決定します。

</details>

### 問2（通し #7）【選択】

HTML Living Standardを管理し、継続的に更新している団体はどれか？

- A. W3C
- B. WHATWG
- C. ISO
- D. IEEE

<details><summary>答えと解説</summary>

**答え:** B. WHATWG

HTML5まではW3Cが策定していましたが、2019年以降のHTML Living StandardはWHATWGが管理しています。

</details>

### 問3（通し #8）【選択】

HTML文書内でコメントを記述する際の正しい書式はどれか？

- A. // コメント
- B. /* コメント */
- C. <!-- コメント -->
- D. # コメント

<details><summary>答えと解説</summary>

**答え:** C. <!-- コメント -->

HTMLでは `<!--` と `-->` で囲んだ部分がコメントとなり、画面には表示されません。

</details>

### 問4（通し #9）【選択】

ブラウザのタブに表示されるページタイトルを設定する要素はどれか？

- A. <head>
- B. <title>
- C. <meta>
- D. <h1>

<details><summary>答えと解説</summary>

**答え:** B. <title>

`<title>` 要素は `<head>` 内に記述し、ブラウザのタブに表示されるページタイトルを設定します。

</details>

### 問5（通し #10）【記述】

HTMLに構文エラーがあってもページが表示されてしまう理由と、正しい構文かどうかを検証するための代表的なツール・サービス名を答えよ。

<details><summary>答えと解説</summary>

**答え:** ブラウザが誤ったマークアップを自動解釈・修正するルールを持っているため。検証には開発者ツール（ソースタブと要素タブの比較）やW3CのMarkup Validation Service（Nu Html Checker）を用いる。

HTMLはエラーを許容して表示を続けますが、意図しない表示崩れの原因になるため、開発者ツールやW3Cの検証サービスで確認することが重要です。

</details>

## 2-2. HTML要素と属性（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-02-html-elements-and-attributes.md) ｜ [📄 テキスト](../text/html-css-basics/02-02-html-elements-and-attributes.md)

### 問1（通し #11）【穴埋め】

要素の中に他の要素を入れる構造を [ ____ ]（入れ子）と呼ぶ。

<details><summary>答えと解説</summary>

**答え:** ネスト

要素の中に別の要素を含めることをネスト（入れ子）と呼びます。

</details>

### 問2（通し #12）【選択】

次のうち、コンテンツや終了タグを持たない「空要素」ではないものはどれか？

- A. <img>
- B. <br>
- C. <p>
- D. <meta>

<details><summary>答えと解説</summary>

**答え:** C. <p>

`<p>` は段落テキストをコンテンツとして持ち、`</p>` で閉じる通常の要素です。img, br, meta は空要素です。

</details>

### 問3（通し #13）【選択】

HTMLのネスト（入れ子）の記述として正しいものはどれか？

- A. <p><strong>強調</p></strong>
- B. <p><strong>強調</strong></p>
- C. <p><strong>強調</p>
- D. <strong><p>強調</strong></p>

<details><summary>答えと解説</summary>

**答え:** B. <p><strong>強調</strong></p>

内側の要素（`<strong>`）は外側の要素（`<p>`）の中で開始し、外側の要素が終わる前に終了する必要があります。

</details>

### 問4（通し #14）【選択】

HTMLの「属性」を記述する場所として正しいものはどれか？

- A. 開始タグの中
- B. 終了タグの中
- C. 開始タグと終了タグの間（コンテンツ部分）
- D. DOCTYPE宣言の中

<details><summary>答えと解説</summary>

**答え:** A. 開始タグの中

属性は `<button type="submit" disabled>` のように開始タグの中に記述します。

</details>

## 2-3. グローバル属性（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-03-global-attributes.md) ｜ [📄 テキスト](../text/html-css-basics/02-03-global-attributes.md)

### 問1（通し #15）【選択】

複数のHTML要素に共通のスタイルや動作を適用したい場合に使用するグローバル属性はどれか？

- A. id
- B. class
- C. title
- D. lang

<details><summary>答えと解説</summary>

**答え:** B. class

class属性は複数の要素に共通のスタイルや動作を適用するために使用します。id属性は一意の識別用です。

</details>

### 問2（通し #16）【選択】

要素にマウスをホバーした際、ツールチップとして補足情報を表示させるグローバル属性はどれか？

- A. style
- B. dir
- C. title
- D. hidden

<details><summary>答えと解説</summary>

**答え:** C. title

title属性を指定すると、ユーザーが要素にマウスカーソルを合わせたときにツールチップが表示されます。

</details>

### 問3（通し #17）【穴埋め】

テキストの表示方向を「右から左」に指定する場合、`dir` 属性の値には [ ____ ] を設定する。

<details><summary>答えと解説</summary>

**答え:** rtl

`dir="rtl"`（right-to-left）で右から左、`dir="ltr"`（left-to-right）で左から右を指定します。

</details>

### 問4（通し #18）【選択】

`hidden` 属性を付与した要素の挙動として正しいものはどれか？

- A. 画面上は非表示だが、スクリーンリーダーでは読み上げられる
- B. 画面上は非表示になり、スクリーンリーダーにも無視される
- C. JavaScriptを使っても再表示できない
- D. `<div>` 要素にしか使用できない

<details><summary>答えと解説</summary>

**答え:** B. 画面上は非表示になり、スクリーンリーダーにも無視される

hidden属性を付けた要素はブラウザに表示されず、スクリーンリーダーでも読み上げられません（CSSやJSで表示可能）。

</details>

### 問5（通し #19）【選択】

`style` 属性の使用を最小限にするのが望ましい理由として、スライドで挙げられているものはどれか？

- A. 古いブラウザで動作しないため
- B. メンテナンス（保守性）が低くなるため
- C. 1つのページに1回しか使えないため
- D. 文字色しか変更できないため

<details><summary>答えと解説</summary>

**答え:** B. メンテナンス（保守性）が低くなるため

style属性は要素に直接スタイルを記述するため、後からまとめて変更するなどの保守性が低くなります。

</details>

## 3. 様々なHTML要素（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/03-various-html-elements.md) ｜ [📄 テキスト](../text/html-css-basics/03-various-html-elements.md)

### 問1（通し #20）【選択】

セマンティックHTMLを採用する主なメリットとして、スライドで挙げられている3つの組み合わせはどれか？

- A. 可読性の向上・アクセシビリティの向上・SEO（検索エンジン最適化）
- B. 通信速度の高速化・データベース連携・暗号化の強化
- C. ブラウザ互換性の完全保証・画像圧縮・自動翻訳
- D. JavaScript不要化・CSS自動生成・サーバー負荷軽減

<details><summary>答えと解説</summary>

**答え:** A. 可読性の向上・アクセシビリティの向上・SEO（検索エンジン最適化）

セマンティックHTMLにより人間と機械の双方にとって文書構造が理解しやすくなり、可読性・アクセシビリティ・SEOの3つが向上します。

</details>

### 問2（通し #21）【穴埋め】

HTML文書内で相対URLの基準となるURLを指定するには、`<head>`内に1回だけ [ ____ ] 要素を記述する。

<details><summary>答えと解説</summary>

**答え:** base

`<base href="...">` を`<head>`内に記述すると、ページ内のすべての相対URLの基準として設定されます。

</details>

### 問3（通し #22）【選択】

テキストの一部を「意味的に強調」して斜体で表示したい場合に使用する要素はどれか？

- A. <i>
- B. <em>
- C. <strong>
- D. <b>

<details><summary>答えと解説</summary>

**答え:** B. <em>

`<em>`は意味的な強調を表し、通常は斜体で表示されます。`<i>`は視覚的な斜体表示、`<strong>`は意味的な強調（太字）です。

</details>

### 問4（通し #23）【穴埋め】

スタイルやスクリプトを適用するために、周囲のテキストと同じ行内で特定のテキスト部分だけを囲むインライン要素は [ ____ ] 要素である。

<details><summary>答えと解説</summary>

**答え:** span

`<span>`はインライン要素のため改行されず、文中の特定部分だけにスタイルを適用したい場合に便利です（ブロック要素は`<div>`）。

</details>

### 問5（通し #24）【選択】

順序付きリスト（`<ol>`）の番号を逆順で表示したいときに指定する属性はどれか？

- A. start
- B. value
- C. reversed
- D. type="desc"

<details><summary>答えと解説</summary>

**答え:** C. reversed

`<ol reversed>`のように値なしの`reversed`属性を指定すると、リストの最後の項目から逆順に番号が付きます。

</details>

### 問6（通し #25）【穴埋め】

用語集やFAQのように「用語」と「その説明」のペアをリスト化する場合、全体を`<dl>`で囲み、用語を`<dt>`、説明を [ ____ ] 要素で記述する。

<details><summary>答えと解説</summary>

**答え:** dd

説明リストは`<dl>`の中に用語を表す`<dt>`と、その説明を表す`<dd>`をペアで配置します。

</details>

### 問7（通し #26）【選択】

テーブルのセルを「垂直方向（行）」に2つ分結合したい場合に指定する属性と値はどれか？

- A. colspan="2"
- B. rowspan="2"
- C. merge="2"
- D. span="2"

<details><summary>答えと解説</summary>

**答え:** B. rowspan="2"

`rowspan`は垂直方向（行）の結合、`colspan`は水平方向（列）の結合を指定します。

</details>

### 問8（通し #27）【選択】

フォームでファイルをアップロードする際に、`<form>`要素の`enctype`属性に指定すべき値はどれか？

- A. application/x-www-form-urlencoded
- B. text/plain
- C. multipart/form-data
- D. application/json

<details><summary>答えと解説</summary>

**答え:** C. multipart/form-data

通常のフォーム送信は`application/x-www-form-urlencoded`（デフォルト）、ファイルアップロード時は`multipart/form-data`を使用します。

</details>

### 問9（通し #28）【穴埋め】

`<label>`要素をクリックしたときに対応する入力要素へ自動フォーカスさせるには、`<label>`の [ ____ ] 属性に入力要素の`id`属性と同じ値を指定する。

<details><summary>答えと解説</summary>

**答え:** for

`<label for="male">`と`<input id="male">`のように`for`属性と`id`属性を一致させることで関連付けられます。

</details>

### 問10（通し #29）【記述】

フォーム送信における `GET` メソッドと `POST` メソッドのデータの送信方法の違いを簡潔に説明しなさい。

<details><summary>答えと解説</summary>

**答え:** GETメソッドは入力データをURLのクエリパラメータとして含めて送信し、POSTメソッドは入力データをHTTPリクエストのボディに含めて送信する。

GETはURLにデータが付加されるため閲覧・共有しやすい一方、POSTはリクエストボディに格納されるためパスワード等の送信に適しています。

</details>

### 問11（通し #30）【選択】

HTMLで表示できる画像フォーマットのうち、XMLベースのベクター画像でアイコンやロゴの表示に適しているものはどれか？

- A. JPEG
- B. PNG
- C. GIF
- D. SVG

<details><summary>答えと解説</summary>

**答え:** D. SVG

SVG（.svg）はW3Cにより開発されたXMLベースのベクター画像フォーマットで、拡大しても劣化せずアイコンやロゴに適しています。

</details>

### 問12（通し #31）【記述】

`<img>`要素の`alt`属性の役割と、`<video>`・`<audio>`要素の`controls`属性の役割をそれぞれ答えなさい。

<details><summary>答えと解説</summary>

**答え:** alt属性は画像の代替テキスト（スクリーンリーダー向けの説明文など）を指定する。controls属性は再生・一時停止・音量調整などの操作コントロールを表示する。

`alt`属性はアクセシビリティや画像非表示時の代替情報として重要であり、`controls`属性はユーザーがメディアを操作するためのUIを表示します。

</details>

## 2-4. CSSとは（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-04-what-is-css.md) ｜ [📄 テキスト](../text/html-css-basics/02-04-what-is-css.md)

### 問1（通し #32）【選択】

複数のHTMLページで同じスタイルを共有したい場合、最も適したCSSの指定方法はどれか？

- A. 外部スタイルシート
- B. 内部スタイルシート
- C. インラインスタイル
- D. @charsetディレクティブ

<details><summary>答えと解説</summary>

**答え:** A. 外部スタイルシート

外部スタイルシートは別ファイル（.css）にスタイルを記述して<link>要素で読み込むため、複数のHTMLページで同じデザインを共有できメンテナンス性が高まります。

</details>

### 問2（通し #33）【穴埋め】

CSSで文字エンコーディングを指定するディレクティブは [ ____ ] であり、CSSファイルの最初に記述する。

<details><summary>答えと解説</summary>

**答え:** @charset

@charset "UTF-8"; のようにファイルの先頭に記述して文字コードを指定します。

</details>

### 問3（通し #34）【選択】

CSSの値の単位のうち、「相対単位」に分類される組み合わせはどれか？

- A. em, ex, %
- B. px, pt, pc
- C. cm, mm, in
- D. px, em, %

<details><summary>答えと解説</summary>

**答え:** A. em, ex, %

em、ex、%は基準値に対する相対単位です。px、in、cm、mm、pt、pcは絶対単位に分類されます。

</details>

### 問4（通し #35）【穴埋め】

CSSでコメントを記述するときは [ ____ ] と */ で囲む。

<details><summary>答えと解説</summary>

**答え:** /*

CSSのコメントは /* と */ で囲んで記述し、複数行にまたがることもできます。

</details>

### 問5（通し #36）【記述】

CSSの「セレクタ」「プロパティ」「値」のそれぞれの役割を簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** セレクタはスタイルを適用する対象を指定し、プロパティは変更するスタイルの種類を指定し、値はプロパティに設定する具体的な内容を指定する。

例：p { color: blue; } では、pがセレクタ、colorがプロパティ、blueが値にあたります。

</details>

## 2-5. セレクタの種類（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-05-selector-types.md) ｜ [📄 テキスト](../text/html-css-basics/02-05-selector-types.md)

### 問1（通し #37）【選択】

HTMLの要素に class="highlight" を指定した場合、CSSでそのクラスを対象とするセレクタの書き方はどれか？

- A. .highlight
- B. #highlight
- C. *highlight
- D. :highlight

<details><summary>答えと解説</summary>

**答え:** A. .highlight

クラスセレクタはクラス名の前にドット（.）を付けて記述します。#はIDセレクタです。

</details>

### 問2（通し #38）【穴埋め】

要素の直下の階層にある子要素のみを対象とするセレクタは [ ____ ] セレクタであり、記号「>」を使う。

<details><summary>答えと解説</summary>

**答え:** 子

p > strong のように「>」を使うのが子セレクタです。空白で区切る子孫セレクタは孫以降の階層にも適用されます。

</details>

### 問3（通し #39）【選択】

マウスカーソルが要素の上に乗っているときだけスタイルを適用する擬似クラスはどれか？

- A. :hover
- B. :active
- C. :focus
- D. :visited

<details><summary>答えと解説</summary>

**答え:** A. :hover

:hoverはカーソルが乗っている状態、:activeはクリック中、:focusはフォーカス中、:visitedは訪問済みリンクを表します。

</details>

### 問4（通し #40）【穴埋め】

要素の直前にコンテンツを挿入する擬似要素は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** ::before

blockquote::before { content: "『"; } のように、::beforeは要素の直前、::afterは要素の直後に適用されます。

</details>

### 問5（通し #41）【記述】

HTMLにおける class 属性と id 属性の使い分けの違いを簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** class属性は複数の要素に共通のスタイルや動作を適用するために使用し、id属性はページ内で特定の要素を一意に識別するために使用する。

同じclass名はページ内で何度でも使えますが、id名はページ内で重複させず一意にするのが原則です。

</details>

## 2-6. CSSの優先度とカスケード（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-06-css-specificity-and-cascade.md) ｜ [📄 テキスト](../text/html-css-basics/02-06-css-specificity-and-cascade.md)

### 問1（通し #42）【選択】

次のセレクタのうち、最も詳細度（優先度）が高いものはどれか？

- A. p#example
- B. #example
- C. p.example
- D. .example

<details><summary>答えと解説</summary>

**答え:** A. p#example

詳細度は p#example が (0,1,0,1)、#example が (0,1,0,0)、p.example が (0,0,1,1)、.example が (0,0,1,0) となり、p#example が最優先です。

</details>

### 問2（通し #43）【穴埋め】

複数のCSSルールが競合する場合、他のどのスタイルよりも最優先させるには値の末尾に [ ____ ] を付ける。

<details><summary>答えと解説</summary>

**答え:** !important

color: red !important; のように記述すると、詳細度や記述順に関わらず最優先で適用されます。

</details>

### 問3（通し #44）【選択】

親要素から子要素へ「継承されない」プロパティの組み合わせはどれか？

- A. margin, padding, border
- B. font-size, color, text-align
- C. color, font-size, border
- D. text-align, margin, color

<details><summary>答えと解説</summary>

**答え:** A. margin, padding, border

font-size や text-align、color などは継承されますが、margin・padding・border などのボックス関連プロパティは継承されません。

</details>

### 問4（通し #45）【穴埋め】

同じ詳細度のセレクタが複数ある場合、[ ____ ] に記述された（読み込まれた）スタイルが優先される。

<details><summary>答えと解説</summary>

**答え:** 後

同じ詳細度であれば後勝ち（後から読み込まれた・後に記述されたルールが上書き）になります。

</details>

### 問5（通し #46）【記述】

セレクタの詳細度 (a, b, c, d) の各要素が何の数を表しているか説明せよ。

<details><summary>答えと解説</summary>

**答え:** aはインラインスタイルの数、bはIDセレクタの数、cはクラスセレクタ・属性セレクタ・擬似クラスの数、dはタグセレクタ・擬似要素の数を表す。

左側の数値が大きいほど優先度が高くなります（例：ID1つ (0,1,0,0) はクラス1つ (0,0,1,0) より強い）。

</details>

## 2-7. コンテンツカテゴリとボックスモデル（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/02-07-content-categories-and-box-model.md) ｜ [📄 テキスト](../text/html-css-basics/02-07-content-categories-and-box-model.md)

### 問1（通し #47）【選択】

ボックスモデルを「内側から外側」の順に正しく並べたものはどれか？

- A. コンテンツ → パディング → ボーダー → マージン
- B. コンテンツ → マージン → ボーダー → パディング
- C. パディング → コンテンツ → ボーダー → マージン
- D. コンテンツ → ボーダー → パディング → マージン

<details><summary>答えと解説</summary>

**答え:** A. コンテンツ → パディング → ボーダー → マージン

ボックスモデルは内側からコンテンツ領域、パディング（内側余白）、ボーダー（枠線）、マージン（外側余白）の4層で構成されます。

</details>

### 問2（通し #48）【穴埋め】

コンテンツ領域とボーダーの間にある内側の余白は [ ____ ] プロパティで設定する。

<details><summary>答えと解説</summary>

**答え:** padding

内側の余白がpadding、ボーダーの外側の余白がmarginです。

</details>

### 問3（通し #49）【選択】

HTML5のコンテンツカテゴリのうち、<img> や <video>、<iframe> などが属するカテゴリはどれか？

- A. 埋め込みコンテンツ
- B. メタデータコンテンツ
- C. セクショニングコンテンツ
- D. ヘディングコンテンツ

<details><summary>答えと解説</summary>

**答え:** A. 埋め込みコンテンツ

他のリソースを文書に埋め込む要素（<img>, <video>, <iframe> など）は埋め込みコンテンツに分類されます。

</details>

### 問4（通し #50）【穴埋め】

<div> や <p> のように新しい行から独立したブロックとして表示される要素を [ ____ ] 要素という。

<details><summary>答えと解説</summary>

**答え:** ブロック

ブロック要素は新しい行から始まり横幅いっぱいに広がります。一方、<span> や <a> などのインライン要素は同じ行に横並びになります。

</details>

### 問5（通し #51）【記述】

インライン要素とブロック要素の表示上の違いと、他の要素を含める（入れ子にする）際のルールを簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** インライン要素は同じ行内に横並びで表示され他のインライン要素を含めることができる。ブロック要素は新しい行から独立したブロックとして表示され、他のブロック要素やインライン要素を含めることができる。

HTML5では分類自体はコンテンツカテゴリに置き換わりましたが、インライン・ブロックの性質は現在もレイアウトの基本として重要です。

</details>

## 4. 様々なCSSプロパティ（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/04-various-css-properties.md) ｜ [📄 テキスト](../text/html-css-basics/04-various-css-properties.md)

### 問1（通し #52）【選択】

box-sizing プロパティで、width と height に「パディングとボーダーを含めたサイズ」を指定したい場合に設定する値はどれか？

- A. content-box
- B. border-box
- C. padding-box
- D. margin-box

<details><summary>答えと解説</summary>

**答え:** B. border-box

デフォルトの content-box はコンテンツ領域のみのサイズですが、border-box を指定するとパディングとボーダーも width / height に含まれます。

</details>

### 問2（通し #53）【穴埋め】

background-size プロパティで、要素全体を隙間なく背景画像で覆うように表示する値は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** cover

cover は要素全体を背景画像でカバーします。contain は画像全体が領域内に収まるようにサイズを調整します。

</details>

### 問3（通し #54）【選択】

position プロパティで、画面をスクロールしてもビューポート（表示領域）の同じ位置に固定表示される値はどれか？

- A. static
- B. relative
- C. absolute
- D. fixed

<details><summary>答えと解説</summary>

**答え:** D. fixed

fixed はビューポート（表示領域）を基準に配置され、スクロールしても位置が固定されます。

</details>

### 問4（通し #55）【穴埋め】

float プロパティによる要素の回り込みを解除したい要素には、[ ____ ] プロパティを指定する。

<details><summary>答えと解説</summary>

**答え:** clear

clear プロパティを指定することで、float の影響を受けずに回り込みを解除できます。

</details>

### 問5（通し #56）【選択】

他の要素と同じ行に横並びで配置しつつ、ブロック要素のように幅（width）や高さ（height）も指定できる display プロパティの値はどれか？

- A. inline
- B. block
- C. inline-block
- D. none

<details><summary>答えと解説</summary>

**答え:** C. inline-block

inline-block はインライン要素のように横に並びながら、ブロック要素のように幅や高さを指定できます。

</details>

### 問6（通し #57）【記述】

CSSの margin: 10px 20px 30px 40px; と指定した場合、上・右・下・左それぞれの余白は何pxになるか答えよ。

<details><summary>答えと解説</summary>

**答え:** 上: 10px、右: 20px、下: 30px、左: 40px

margin や padding の4値指定は、上から時計回りに「上・右・下・左」の順で適用されます。

</details>

## 5. レイアウトデザインの基礎（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/html-css-basics/05-layout-design-basics.md) ｜ [📄 テキスト](../text/html-css-basics/05-layout-design-basics.md)

### 問1（通し #58）【選択】

同じURLと同じHTML/CSSを使用し、CSSメディアクエリで画面サイズに応じてスタイルを切り替えるマルチデバイス対応方式はどれか？

- A. レスポンシブデザイン
- B. ダイナミックサービング
- C. セパレートURL
- D. リキッドサービング

<details><summary>答えと解説</summary>

**答え:** A. レスポンシブデザイン

レスポンシブデザインは同一URL・同一HTML/CSSを返し、ブラウザ側でCSSメディアクエリによりスタイルを切り替えます。SEOに有利で1つのコードベースで管理できます。

</details>

### 問2（通し #59）【穴埋め】

レスポンシブデザインを実装する際、HTMLのhead内に記述して画面幅にビューポートを合わせるタグは <meta name="[ ____ ]" content="width=device-width, initial-scale=1.0"> である。

<details><summary>答えと解説</summary>

**答え:** viewport

meta viewportタグで width=device-width（画面幅に合わせる）と initial-scale=1.0（初期拡大率100%）を指定します。

</details>

### 問3（通し #60）【選択】

CSS Gridで、グリッドコンテナ内のアイテムを「垂直方向」に整列するプロパティはどれか？

- A. justify-items
- B. align-items
- C. grid-template-rows
- D. flex-direction

<details><summary>答えと解説</summary>

**答え:** B. align-items

align-items はグリッド内のアイテムを垂直方向に整列します。水平方向の整列は justify-items を使用します。

</details>

### 問4（通し #61）【穴埋め】

Flexboxでコンテナの幅を超えたアイテムを次の行に折り返すには、コンテナに flex-wrap: [ ____ ]; を指定する。

<details><summary>答えと解説</summary>

**答え:** wrap

flex-wrap のデフォルトは nowrap（折り返さない）であり、wrap を指定するとコンテナ幅を超えた際に次の行へ折り返されます。

</details>

### 問5（通し #62）【選択】

Flexboxにおいて、アイテムAに flex-shrink: 1、アイテムBに flex-shrink: 2 を指定したとき、コンテナ縮小時にアイテムBが担当する縮小分の割合はどれか？

- A. 1/2
- B. 1/3
- C. 2/3
- D. 縮小しない

<details><summary>答えと解説</summary>

**答え:** C. 2/3

縮小率は各アイテムの flex-shrink 値の合計（1 + 2 = 3）を基準に計算されるため、アイテムAは1/3、アイテムBは2/3を担当します。

</details>

### 問6（通し #63）【記述】

CSS Grid（グリッドレイアウト）とFlexbox（フレキシブルレイアウト）で、親要素をそれぞれのコンテナにするために指定する display プロパティの値を2つずつ挙げよ。

<details><summary>答えと解説</summary>

**答え:** Grid: grid, inline-grid / Flexbox: flex, inline-flex

グリッドコンテナには display: grid または inline-grid を、フレックスコンテナには display: flex または inline-flex を指定します。

</details>
