# データのライセンス

このリポジトリのプログラム（`index.html` のコード）は MIT License（[LICENSE](LICENSE)）です。
データファイルは、元になったデータの条件に合わせて、次のライセンスで配布します。

## skydata.json — CC BY-SA 2.0

星・星座線・星座の境界・天の川をまとめたデータです。
星座線が CC BY-SA 2.0 の素材なので、このファイル全体を
**[クリエイティブ・コモンズ 表示 - 継承 2.0（CC BY-SA 2.0）](https://creativecommons.org/licenses/by-sa/2.0/deed.ja)** で配布します。
改変して再配布するときも、同じ CC BY-SA 2.0（またはそれ以降の同じ条件のバージョン）にしてください。

含まれるもの、出典、加えた変更：

| 内容 | 出典 | このファイルでの変更 |
|---|---|---|
| 星座線 | Sky &amp; Telescope 誌の星座図の線（IAU星座図の線）。Stellarium のスカイカルチャー「modern_st」（Paul Krizak、Jonathan E. Piskor、G. Zotti 拡張）、CC BY-SA 2.0 | ヒッパルコス番号を星の位置に置き換え。けんびきょう座とテーブルさん座は S&amp;T に線がないため、d3-celestial の線（IAU星座図をもとにしたもの）に差し替え |
| 星の位置・明るさ・色 | XHIP: An Extended Hipparcos Compilation（Anderson &amp; Francis 2012）を [d3-celestial](https://github.com/ofrohn/d3-celestial) が変換したもの | 6.5等までに絞り、数値を圧縮 |
| 星座の境界 | Catalogue of Constellation Boundary Data（Davenhall &amp; Leggett 1989）を d3-celestial が変換したもの | 線を細かく分割 |
| 天の川 | Milky Way Outline Catalog（Jose R. Vieira）を d3-celestial が変換したもの | 輪郭から明るさの標本点を作成 |

表示の例：
「星座線：Sky &amp; Telescope / Stellarium modern_st（CC BY-SA 2.0）。星・境界・天の川：d3-celestial（Olaf Frohn）経由の XHIP、Davenhall &amp; Leggett、J. R. Vieira。加工：YUNOMA」

## learn.json — 文章は CC BY 4.0

学習モードの文章（88星座の解説とシナリオ24本）は © 2026 YUNOMA、
**[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)** です。
神話は古典文献（アラトス、偽エラトステネス、ヒュギヌス、オウィディウス、アポロドーロスほか）にある筋をもとに、新たに書いた文章です。

このファイルに入っている星の記号（α・β…）の位置と、メシエ天体・NGC天体の位置は d3-celestial のデータ（BSD 3-Clause、
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)）から、それ以外の天体の位置は公開されている座標から作りました。

## 画像

`og.png`、`icon.svg`、`apple-touch-icon.png` は MIT License（プログラムと同じ）です。`og.png` の星空はこのアプリの画面です。
