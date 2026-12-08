# 📘 HTML/CSS講座 基礎 / 5. レイアウトデザインの基礎 勉強ノート

> [📄 完全テキスト](../../text/html-css-basics/05-layout-design-basics.md) ｜ [📝 確認問題](../../quiz/html-css-basics-quiz.md) ｜ [第3回まとめ](../by-lesson/lesson-03.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] CSSの基本書式の理解
- [ ] セレクタの種類の把握
- [ ] classセレクタの指定方法

## 📌 単元要約

マルチデバイス対応の基本方式（レスポンシブデザイン・ダイナミックサービング・セパレートURL）と、meta viewportタグおよび@mediaルールによるレスポンシブデザインの実装手順を学ぶ単元です。さらに、2次元レイアウトを実現するCSS Grid（グリッドレイアウト）と、柔軟な1次元配置を行うFlexbox（フレキシブルレイアウト）の基本構造および主要プロパティを解説します。

## 📝 要点サマリー

- マルチデバイス対応の3方式（レスポンシブデザイン・ダイナミックサービング・セパレートURL）の違いとSEO・運用コストの特徴
- レスポンシブデザインの実装手順：① meta viewportタグの記述、② @mediaルールによるブレイクポイントごとのCSS記述
- レスポンシブレイアウトはリキッド・フレキシブル・グリッドの各レイアウト方式を組み合わせて実現する
- CSS Gridは行（row）と列（column）を同時に管理できる2次元レイアウトで、display: grid / inline-grid を親要素に指定する
- グリッドの基本構造：コンテナ・アイテム・ライン（正/負の番号）・トラック・セル・エリア
- grid-template-columns / grid-template-rows で列・行の数とサイズを指定し、justify-items / align-items でアイテムを整列する
- Flexboxは display: flex / inline-flex を親要素に指定し、主軸（main axis）と交差軸（cross axis）で配置を制御する
- flex-direction / flex-wrap で並び方向と折り返しを、order / flex-grow / flex-shrink でアイテムの表示順と伸縮比率を制御する

## 💻 重要コマンド・コード例

**ページ10（マルチデバイス対応とレスポンシブデザイン - レスポンシブデザイン）**

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**ページ11（マルチデバイス対応とレスポンシブデザイン - レスポンシブデザイン）**

```
/* スマートフォン用 */
@media (max-width: 600px) {
  body {font-size: 14px;}
}
/* タブレット用 */
@media (min-width: 601px) and (max-width: 1024px) {
  body {font-size: 16px;}
}
/* デスクトップ用 */
@media (min-width: 1025px) {
  body {font-size: 18px;}
}
```

**ページ21（グリッドレイアウト - グリッドに関するプロパティ）**

```
<div id="container"> <!-- コンテナ -->
  <div id="item1">1</div> <!-- アイテム -->
  <div id="item2">2</div> <!-- アイテム -->
  <div id="item3">3</div> <!-- アイテム -->
</div>
```

**ページ21（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  width: 500px;
  height: 300px;
}
```

**ページ22（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  grid-template-columns: 100px 50px;
  grid-template-rows: 100px 50px;
}
```

**ページ22（グリッドレイアウト - グリッドに関するプロパティ）**

```
#container {
  display: grid;
  grid-template-columns: 50% 50%;
  grid-template-rows: 50% 50%;
}
```

**ページ33（フレキシブルレイアウト - フレックスボックスに関するプロパティ）**

```
#container {
  display: flex;
  width: 500px;
  height: 300px;
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| マルチデバイス対応 | PC・スマートフォン・タブレットなど様々なデバイスに対応し、最適な表示と操作性を提供する設計。 |
| レスポンシブデザイン | 同じURL・同じHTML/CSSを使用し、CSSメディアクエリで画面サイズ・解像度に合わせてレイアウトを動的に調整する手法。SEOに有利で管理しやすい。 |
| ダイナミックサービング | 同じURLのまま、サーバー側でデバイスの種類を検出してデバイスごとに異なるHTML/CSSを返す手法。 |
| セパレートURL | デスクトップ用（example.com）とモバイル用（m.example.com）など異なるURLを用意する手法。運用コストが高くなる。 |
| meta viewport | 画面上の仮想ウィンドウのサイズを指定するHTMLタグ。例: <meta name="viewport" content="width=device-width, initial-scale=1.0">。 |
| @media（メディアクエリ） | 画面幅（ブレイクポイント）などの条件に応じて異なるCSSスタイルを適用するためのルール。 |
| グリッドレイアウト（CSS Grid Layout） | 行（row）と列（column）の2次元で要素を配置するCSSレイアウトシステム。親要素に display: grid / inline-grid を指定する。 |
| grid-template-columns / grid-template-rows | グリッドコンテナ内の列（columns）および行（rows）の数と幅・高さを px や % などで指定するプロパティ。 |
| justify-items / align-items | グリッド内のアイテムを水平方向（justify-items）・垂直方向（align-items）に整列するプロパティ。値は start / end / center / stretch。 |
| ライン / トラック / セル / エリア | グリッドの構成要素。ラインは区切り線、トラックは行・列、セルは最小単位の1マス、エリアは1つ以上のセルの集まり。 |
| フレキシブルレイアウト（Flexbox） | 画面サイズやコンテナ幅に応じて要素のサイズ・配置を柔軟に変更するCSSレイアウトシステム。親要素に display: flex / inline-flex を指定する。 |
| 主軸（main axis）/ 交差軸（cross axis） | Flexboxにおいて、アイテムが配置される方向に走る軸が主軸、それに垂直に走る軸が交差軸。 |
| flex-direction | フレックスアイテムの配置方向を設定するプロパティ。row（デフォルト）/ row-reverse / column / column-reverse がある。 |
| flex-wrap | フレックスアイテムがコンテナ幅を超えたときに折り返すかを指定するプロパティ。nowrap（デフォルト）/ wrap / wrap-reverse がある。 |
| order / flex-grow / flex-shrink | フレックスアイテムに指定するプロパティ。orderは表示順序（デフォルト0）、flex-growは余白の拡張比率（デフォルト0）、flex-shrinkは縮小比率（デフォルト1）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
