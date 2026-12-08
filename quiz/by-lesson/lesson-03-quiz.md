# 📝 第3回：[HTML/CSS] CSS 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第3回 まとめノート](../../notes/by-lesson/lesson-03.md)
- 収録単元: 6 単元 ／ 問題数: **32 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 2-4. CSSとは（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-04-what-is-css.md) ｜ [📄 テキスト](../../text/html-css-basics/02-04-what-is-css.md)

### 問1（通し #1）【選択】

複数のHTMLページで同じスタイルを共有したい場合、最も適したCSSの指定方法はどれか？

- A. 外部スタイルシート
- B. 内部スタイルシート
- C. インラインスタイル
- D. @charsetディレクティブ

<details><summary>答えと解説</summary>

**答え:** A. 外部スタイルシート

外部スタイルシートは別ファイル（.css）にスタイルを記述して<link>要素で読み込むため、複数のHTMLページで同じデザインを共有できメンテナンス性が高まります。

</details>

### 問2（通し #2）【穴埋め】

CSSで文字エンコーディングを指定するディレクティブは [ ____ ] であり、CSSファイルの最初に記述する。

<details><summary>答えと解説</summary>

**答え:** @charset

@charset "UTF-8"; のようにファイルの先頭に記述して文字コードを指定します。

</details>

### 問3（通し #3）【選択】

CSSの値の単位のうち、「相対単位」に分類される組み合わせはどれか？

- A. em, ex, %
- B. px, pt, pc
- C. cm, mm, in
- D. px, em, %

<details><summary>答えと解説</summary>

**答え:** A. em, ex, %

em、ex、%は基準値に対する相対単位です。px、in、cm、mm、pt、pcは絶対単位に分類されます。

</details>

### 問4（通し #4）【穴埋め】

CSSでコメントを記述するときは [ ____ ] と */ で囲む。

<details><summary>答えと解説</summary>

**答え:** /*

CSSのコメントは /* と */ で囲んで記述し、複数行にまたがることもできます。

</details>

### 問5（通し #5）【記述】

CSSの「セレクタ」「プロパティ」「値」のそれぞれの役割を簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** セレクタはスタイルを適用する対象を指定し、プロパティは変更するスタイルの種類を指定し、値はプロパティに設定する具体的な内容を指定する。

例：p { color: blue; } では、pがセレクタ、colorがプロパティ、blueが値にあたります。

</details>

## 2-5. セレクタの種類（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-05-selector-types.md) ｜ [📄 テキスト](../../text/html-css-basics/02-05-selector-types.md)

### 問1（通し #6）【選択】

HTMLの要素に class="highlight" を指定した場合、CSSでそのクラスを対象とするセレクタの書き方はどれか？

- A. .highlight
- B. #highlight
- C. *highlight
- D. :highlight

<details><summary>答えと解説</summary>

**答え:** A. .highlight

クラスセレクタはクラス名の前にドット（.）を付けて記述します。#はIDセレクタです。

</details>

### 問2（通し #7）【穴埋め】

要素の直下の階層にある子要素のみを対象とするセレクタは [ ____ ] セレクタであり、記号「>」を使う。

<details><summary>答えと解説</summary>

**答え:** 子

p > strong のように「>」を使うのが子セレクタです。空白で区切る子孫セレクタは孫以降の階層にも適用されます。

</details>

### 問3（通し #8）【選択】

マウスカーソルが要素の上に乗っているときだけスタイルを適用する擬似クラスはどれか？

- A. :hover
- B. :active
- C. :focus
- D. :visited

<details><summary>答えと解説</summary>

**答え:** A. :hover

:hoverはカーソルが乗っている状態、:activeはクリック中、:focusはフォーカス中、:visitedは訪問済みリンクを表します。

</details>

### 問4（通し #9）【穴埋め】

要素の直前にコンテンツを挿入する擬似要素は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** ::before

blockquote::before { content: "『"; } のように、::beforeは要素の直前、::afterは要素の直後に適用されます。

</details>

### 問5（通し #10）【記述】

HTMLにおける class 属性と id 属性の使い分けの違いを簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** class属性は複数の要素に共通のスタイルや動作を適用するために使用し、id属性はページ内で特定の要素を一意に識別するために使用する。

同じclass名はページ内で何度でも使えますが、id名はページ内で重複させず一意にするのが原則です。

</details>

## 2-6. CSSの優先度とカスケード（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-06-css-specificity-and-cascade.md) ｜ [📄 テキスト](../../text/html-css-basics/02-06-css-specificity-and-cascade.md)

### 問1（通し #11）【選択】

次のセレクタのうち、最も詳細度（優先度）が高いものはどれか？

- A. p#example
- B. #example
- C. p.example
- D. .example

<details><summary>答えと解説</summary>

**答え:** A. p#example

詳細度は p#example が (0,1,0,1)、#example が (0,1,0,0)、p.example が (0,0,1,1)、.example が (0,0,1,0) となり、p#example が最優先です。

</details>

### 問2（通し #12）【穴埋め】

複数のCSSルールが競合する場合、他のどのスタイルよりも最優先させるには値の末尾に [ ____ ] を付ける。

<details><summary>答えと解説</summary>

**答え:** !important

color: red !important; のように記述すると、詳細度や記述順に関わらず最優先で適用されます。

</details>

### 問3（通し #13）【選択】

親要素から子要素へ「継承されない」プロパティの組み合わせはどれか？

- A. margin, padding, border
- B. font-size, color, text-align
- C. color, font-size, border
- D. text-align, margin, color

<details><summary>答えと解説</summary>

**答え:** A. margin, padding, border

font-size や text-align、color などは継承されますが、margin・padding・border などのボックス関連プロパティは継承されません。

</details>

### 問4（通し #14）【穴埋め】

同じ詳細度のセレクタが複数ある場合、[ ____ ] に記述された（読み込まれた）スタイルが優先される。

<details><summary>答えと解説</summary>

**答え:** 後

同じ詳細度であれば後勝ち（後から読み込まれた・後に記述されたルールが上書き）になります。

</details>

### 問5（通し #15）【記述】

セレクタの詳細度 (a, b, c, d) の各要素が何の数を表しているか説明せよ。

<details><summary>答えと解説</summary>

**答え:** aはインラインスタイルの数、bはIDセレクタの数、cはクラスセレクタ・属性セレクタ・擬似クラスの数、dはタグセレクタ・擬似要素の数を表す。

左側の数値が大きいほど優先度が高くなります（例：ID1つ (0,1,0,0) はクラス1つ (0,0,1,0) より強い）。

</details>

## 2-7. コンテンツカテゴリとボックスモデル（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/02-07-content-categories-and-box-model.md) ｜ [📄 テキスト](../../text/html-css-basics/02-07-content-categories-and-box-model.md)

### 問1（通し #16）【選択】

ボックスモデルを「内側から外側」の順に正しく並べたものはどれか？

- A. コンテンツ → パディング → ボーダー → マージン
- B. コンテンツ → マージン → ボーダー → パディング
- C. パディング → コンテンツ → ボーダー → マージン
- D. コンテンツ → ボーダー → パディング → マージン

<details><summary>答えと解説</summary>

**答え:** A. コンテンツ → パディング → ボーダー → マージン

ボックスモデルは内側からコンテンツ領域、パディング（内側余白）、ボーダー（枠線）、マージン（外側余白）の4層で構成されます。

</details>

### 問2（通し #17）【穴埋め】

コンテンツ領域とボーダーの間にある内側の余白は [ ____ ] プロパティで設定する。

<details><summary>答えと解説</summary>

**答え:** padding

内側の余白がpadding、ボーダーの外側の余白がmarginです。

</details>

### 問3（通し #18）【選択】

HTML5のコンテンツカテゴリのうち、<img> や <video>、<iframe> などが属するカテゴリはどれか？

- A. 埋め込みコンテンツ
- B. メタデータコンテンツ
- C. セクショニングコンテンツ
- D. ヘディングコンテンツ

<details><summary>答えと解説</summary>

**答え:** A. 埋め込みコンテンツ

他のリソースを文書に埋め込む要素（<img>, <video>, <iframe> など）は埋め込みコンテンツに分類されます。

</details>

### 問4（通し #19）【穴埋め】

<div> や <p> のように新しい行から独立したブロックとして表示される要素を [ ____ ] 要素という。

<details><summary>答えと解説</summary>

**答え:** ブロック

ブロック要素は新しい行から始まり横幅いっぱいに広がります。一方、<span> や <a> などのインライン要素は同じ行に横並びになります。

</details>

### 問5（通し #20）【記述】

インライン要素とブロック要素の表示上の違いと、他の要素を含める（入れ子にする）際のルールを簡潔に説明せよ。

<details><summary>答えと解説</summary>

**答え:** インライン要素は同じ行内に横並びで表示され他のインライン要素を含めることができる。ブロック要素は新しい行から独立したブロックとして表示され、他のブロック要素やインライン要素を含めることができる。

HTML5では分類自体はコンテンツカテゴリに置き換わりましたが、インライン・ブロックの性質は現在もレイアウトの基本として重要です。

</details>

## 4. 様々なCSSプロパティ（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/04-various-css-properties.md) ｜ [📄 テキスト](../../text/html-css-basics/04-various-css-properties.md)

### 問1（通し #21）【選択】

box-sizing プロパティで、width と height に「パディングとボーダーを含めたサイズ」を指定したい場合に設定する値はどれか？

- A. content-box
- B. border-box
- C. padding-box
- D. margin-box

<details><summary>答えと解説</summary>

**答え:** B. border-box

デフォルトの content-box はコンテンツ領域のみのサイズですが、border-box を指定するとパディングとボーダーも width / height に含まれます。

</details>

### 問2（通し #22）【穴埋め】

background-size プロパティで、要素全体を隙間なく背景画像で覆うように表示する値は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** cover

cover は要素全体を背景画像でカバーします。contain は画像全体が領域内に収まるようにサイズを調整します。

</details>

### 問3（通し #23）【選択】

position プロパティで、画面をスクロールしてもビューポート（表示領域）の同じ位置に固定表示される値はどれか？

- A. static
- B. relative
- C. absolute
- D. fixed

<details><summary>答えと解説</summary>

**答え:** D. fixed

fixed はビューポート（表示領域）を基準に配置され、スクロールしても位置が固定されます。

</details>

### 問4（通し #24）【穴埋め】

float プロパティによる要素の回り込みを解除したい要素には、[ ____ ] プロパティを指定する。

<details><summary>答えと解説</summary>

**答え:** clear

clear プロパティを指定することで、float の影響を受けずに回り込みを解除できます。

</details>

### 問5（通し #25）【選択】

他の要素と同じ行に横並びで配置しつつ、ブロック要素のように幅（width）や高さ（height）も指定できる display プロパティの値はどれか？

- A. inline
- B. block
- C. inline-block
- D. none

<details><summary>答えと解説</summary>

**答え:** C. inline-block

inline-block はインライン要素のように横に並びながら、ブロック要素のように幅や高さを指定できます。

</details>

### 問6（通し #26）【記述】

CSSの margin: 10px 20px 30px 40px; と指定した場合、上・右・下・左それぞれの余白は何pxになるか答えよ。

<details><summary>答えと解説</summary>

**答え:** 上: 10px、右: 20px、下: 30px、左: 40px

margin や padding の4値指定は、上から時計回りに「上・右・下・左」の順で適用されます。

</details>

## 5. レイアウトデザインの基礎（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/html-css-basics/05-layout-design-basics.md) ｜ [📄 テキスト](../../text/html-css-basics/05-layout-design-basics.md)

### 問1（通し #27）【選択】

同じURLと同じHTML/CSSを使用し、CSSメディアクエリで画面サイズに応じてスタイルを切り替えるマルチデバイス対応方式はどれか？

- A. レスポンシブデザイン
- B. ダイナミックサービング
- C. セパレートURL
- D. リキッドサービング

<details><summary>答えと解説</summary>

**答え:** A. レスポンシブデザイン

レスポンシブデザインは同一URL・同一HTML/CSSを返し、ブラウザ側でCSSメディアクエリによりスタイルを切り替えます。SEOに有利で1つのコードベースで管理できます。

</details>

### 問2（通し #28）【穴埋め】

レスポンシブデザインを実装する際、HTMLのhead内に記述して画面幅にビューポートを合わせるタグは <meta name="[ ____ ]" content="width=device-width, initial-scale=1.0"> である。

<details><summary>答えと解説</summary>

**答え:** viewport

meta viewportタグで width=device-width（画面幅に合わせる）と initial-scale=1.0（初期拡大率100%）を指定します。

</details>

### 問3（通し #29）【選択】

CSS Gridで、グリッドコンテナ内のアイテムを「垂直方向」に整列するプロパティはどれか？

- A. justify-items
- B. align-items
- C. grid-template-rows
- D. flex-direction

<details><summary>答えと解説</summary>

**答え:** B. align-items

align-items はグリッド内のアイテムを垂直方向に整列します。水平方向の整列は justify-items を使用します。

</details>

### 問4（通し #30）【穴埋め】

Flexboxでコンテナの幅を超えたアイテムを次の行に折り返すには、コンテナに flex-wrap: [ ____ ]; を指定する。

<details><summary>答えと解説</summary>

**答え:** wrap

flex-wrap のデフォルトは nowrap（折り返さない）であり、wrap を指定するとコンテナ幅を超えた際に次の行へ折り返されます。

</details>

### 問5（通し #31）【選択】

Flexboxにおいて、アイテムAに flex-shrink: 1、アイテムBに flex-shrink: 2 を指定したとき、コンテナ縮小時にアイテムBが担当する縮小分の割合はどれか？

- A. 1/2
- B. 1/3
- C. 2/3
- D. 縮小しない

<details><summary>答えと解説</summary>

**答え:** C. 2/3

縮小率は各アイテムの flex-shrink 値の合計（1 + 2 = 3）を基準に計算されるため、アイテムAは1/3、アイテムBは2/3を担当します。

</details>

### 問6（通し #32）【記述】

CSS Grid（グリッドレイアウト）とFlexbox（フレキシブルレイアウト）で、親要素をそれぞれのコンテナにするために指定する display プロパティの値を2つずつ挙げよ。

<details><summary>答えと解説</summary>

**答え:** Grid: grid, inline-grid / Flexbox: flex, inline-flex

グリッドコンテナには display: grid または inline-grid を、フレックスコンテナには display: flex または inline-flex を指定します。

</details>
