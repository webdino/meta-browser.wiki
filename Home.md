# このリポジトリについて

このリポジトリではFirefox 45ESRと[B2G](https://wiki.mozilla.org/B2G)のYoctoレシピを提供しています。Gecko (Firefox) を組み込み向けに移植するプロジェクト全体については [Gecko Embedded リポジトリ](https://github.com/mozilla-japan/gecko-embedded) を参照してください。

## ブランチ

WebブラウザのYoctoレシピとしては[OSSystems/meta-browser](https://github.com/OSSystems/meta-browser)がメジャーですので、将来的にそこに取り込んでもらうことを目論んでいます。

現在はOSSystems版をベースにWayland対応やアクセラレーション有効化パッチを追加した版を以下のブランチで管理しています。

* [gem-firefox-45.6.0esr](https://github.com/mozilla-japan/meta-browser/tree/gem-firefox-45.6.0esr)
* [gem-firefox-45.9.0esr](https://github.com/mozilla-japan/meta-browser/tree/gem-firefox-45.9.0esr)
* [firefox-52.1esr](https://github.com/mozilla-japan/meta-browser/tree/gem-firefox-52.1.esr)
    * OSSystems版にはまだFirefox 52のレシピが存在しないため、独自にバージョンアップした版を用意しています。

B2Gをビルドできるようにしたブランチも存在しますが、upstreamで開発が終了しているため、当レシピもメンテナンスを終了しています。

* [b2g](https://github.com/mozilla-japan/meta-browser/tree/b2g)

## ビルド・設定手順

### NXP i.MX6

* [i.MX6 SABRE ビルド手順](Build-iMX6-SABRE)
* [Wandboard ビルド手順](Build-Wandboard)

### Renesas RZ/G1E

* [RZ/G1E StarterKit ビルド手順](Build-RZ-G1E)
* [RZ/G1E StarterKit デバッグ手順](Debug-RZ-G1E)
* [RZ/G1E StarterKit 設定Tips](Build-RZ-G1E)

### Renesas RZ/G1M

* [iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) ビルド手順](Build-RainboW-G20D-Q7)
* [Armadillo-EVA 1500 ビルドTips](Build-Armadillo-EVA 1500)

### DragonBoard 410c

* [DragonBoard 410c ビルド手順](Build-DragonBoard-410c)

### Tips

* [Bitbake Tips](Tips-bitbake)

### 開発ボード

開発ボードの説明や入手方法などは [gecko-embedded リポジトリの Wiki ページ](https://github.com/mozilla-japan/gecko-embedded/wiki/Developer-Boards)をご覧ください。