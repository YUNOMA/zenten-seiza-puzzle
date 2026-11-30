# 全天 星座パズル

![全天 星座パズル](og.png)

継ぎ目のない1枚の本物の全天に、88星座のカードを当てはめるブラウザゲームです。
星座の物語や、星座の中にある天体の場所を学べる学習モードもあります。

**遊ぶ：https://YOUR-NAME.github.io/zenten-seiza-puzzle/**
（公開したら、この URL を自分のものに書き換えてください）

<p>
<img src="docs/game.png" width="260" alt="パズルの画面">
<img src="docs/learn.png" width="260" alt="学習モードの画面">
</p>

## モード

| モード | 内容 |
|---|---|
| ビギナー | 星座の星だけを表示。空にもカードにも星座線があります（48星座 / 88星座） |
| エキスパート | 星座の星だけを表示。星座線はありません（48星座 / 88星座） |
| マスター | 6等までのすべての星（約5,000個）から探します。88星座 |
| 学習 | 星座をタップすると物語と見どころが読めます。シナリオ24本で、神話や歴史にそって空が星座をめぐります |

## 遊び方

- 空をドラッグすると回転、2本の指でつまむと拡大・縮小（PC はマウスホイール）。天の北極の方向が常に画面の上です
- 下のカードを上へドラッグすると、その星座が、いまの空での大きさと向きで現れます。星に重ねて離せば正解
- カードを持ったまま、別の指で空を動かすこともできます（2本指プレイ）
- わからないときは、カードをタップして選び、右上のアシストで星座の範囲を表示（1回につき30秒加算）
- すべて当てはめたらクリア。モードごとの最速タイムが記録されます（ブラウザ内に保存）

画面右上の「遊び方」でも、アニメーションで説明しています。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（HTML・CSS・JavaScript） |
| `d3geo.js` | 描画に使う d3-geo / d3-array |
| `skydata.json` | 星・星座線・星座の境界・天の川のデータ |
| `learn.json` | 学習モードの文章と、星の記号・天体の位置 |
| `icon.svg`、`apple-touch-icon.png` | アイコン |
| `og.png` | SNS でリンクを貼ったときのプレビュー画像 |

ビルドは不要です。サーバーに置くだけで動きます。

## GitHub Pages で公開する

1. GitHub で新しいリポジトリを作る（例：`zenten-seiza-puzzle`、Public）
2. このフォルダの中身をすべてアップロードする（「Add file」→「Upload files」。`docs` フォルダと `.nojekyll` も含めて）
3. リポジトリの「Settings」→「Pages」で、Source を「Deploy from a branch」、Branch を `main` と `/ (root)` にして保存
4. 数分たつと `https://ユーザー名.github.io/zenten-seiza-puzzle/` で遊べるようになります
5. `index.html` の先頭にある `og:url` と `og:image` の `YOUR-NAME` を自分のユーザー名に書き換える（SNS のプレビューカード用）。この README の URL も同じように書き換えてください

## 手元で動かす

データを `fetch` で読み込むので、ファイルを直接開くのではなく、簡単なサーバーを立ててください。

```sh
python3 -m http.server 8000
# → http://localhost:8000 を開く
```

## クレジットとライセンス

- プログラム：MIT License（[LICENSE](LICENSE)）
- `skydata.json`：CC BY-SA 2.0（星座線を含むため）／ `learn.json` の文章：CC BY 4.0 — 詳しくは [DATA-LICENSE.md](DATA-LICENSE.md)
- 使っている他のソフトウェア・データ・フォント：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
  - 星座線：Sky &amp; Telescope 誌の星座図の線（Stellarium modern_st、CC BY-SA 2.0）。けんびきょう座とテーブルさん座は S&amp;T に線がないため、d3-celestial の線（IAU星座図をもとにしたもの）
  - 星・星の記号・星座の境界・天の川・天体：[d3-celestial](https://github.com/ofrohn/d3-celestial)（Olaf Frohn、BSD 3-Clause）経由の XHIP ほか
  - 描画：d3-geo / d3-array（Mike Bostock、ISC）
  - フォント：M PLUS Rounded 1c（SIL Open Font License 1.1）
- 神話は古典文献（アラトス『ファイノメナ』、偽エラトステネス『星座物語』、ヒュギヌス『天文詩』、オウィディウス『変身物語』『祭暦』、アポロドーロス『ギリシア神話』ほか）にある筋をもとにしています。距離や年代などの数値はおおよその値です

## 更新履歴

- **1.1**
  - 2本指プレイ：片方の指でカードを持ったまま、もう片方の指で空を動かせるように
  - 縮小の上限を、画面の短い辺で90°・四隅で中心から75°までに（どの画面の形でも端のゆがみを抑える）。始めの視野は80°
  - ペンでカードを動かすときは、星座をペン先の位置にそのまま表示（指のときは、隠れないよう少し上に表示）
- **1.0** 最初の公開

## 制作

Ver 1.1 — Made by YUNOMA &amp; Claude Opus 5.5（Anthropic）
