# 📝 第2回：[HTML/CSS] HTML 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第2回 まとめノート](../../notes/by-lesson/lesson-02.md)
- 収録単元: 5 単元 ／ 問題数: **31 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 1. Webシステムの概要/環境構築（第2回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/01-web-system-overview-and-setup.md) ｜ [📄 テキスト](../../text/html-css-basics/01-web-system-overview-and-setup.md)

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

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-01-what-is-html.md) ｜ [📄 テキスト](../../text/html-css-basics/02-01-what-is-html.md)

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

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-02-html-elements-and-attributes.md) ｜ [📄 テキスト](../../text/html-css-basics/02-02-html-elements-and-attributes.md)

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

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-03-global-attributes.md) ｜ [📄 テキスト](../../text/html-css-basics/02-03-global-attributes.md)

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

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/03-various-html-elements.md) ｜ [📄 テキスト](../../text/html-css-basics/03-various-html-elements.md)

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
