# 📘 HTML/CSS講座 基礎 / 3. 様々なHTML要素 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/03-various-html-elements.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第2回まとめ](../by-lesson/lesson-02.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] HTMLの基本書式の理解
- [ ] フォーム部品の扱い
- [ ] ハイパーリンクの理解

## 📌 単元要約

本単元では、Webページを論理的かつ意味的に構築するための様々なHTML要素と属性を体系的に学びます。セマンティックHTMLとセクショニング要素によるページ構造化から始まり、`<head>`内のメタ情報（meta・title・link・style・script・base）、テキストや領域の表現（p・a・strong・em・div・span等）、リスト（ul・ol・li・dl）、テーブル（table・tr・th・td・thead・tbody・tfoot）、フォーム（form・label・input・select・textarea・button）、さらに画像・動画・音声（img・video・audio）と対応フォーマットまで網羅的に習得します。

## 📝 要点サマリー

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

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
