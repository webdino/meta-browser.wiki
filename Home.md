# このリポジトリについて

このリポジトリではFirefox 45ESRと[B2G](https://wiki.mozilla.org/B2G)のYoctoレシピを提供しています。Gecko (Firefox) を組み込み向けに移植するプロジェクト全体については [Gecko Embedded リポジトリ](https://github.com/webdino/gecko-embedded) を参照してください。

## ブランチ

WebブラウザのYoctoレシピとしては[OSSystems/meta-browser](https://github.com/OSSystems/meta-browser)がメジャーですので、将来的にそこに取り込んでもらうことを目論んでいます。

現在は[OSSystems版](OSSystems/meta-browser)をベースにWayland対応やアクセラレーション有効化パッチを追加した版を以下のブランチで管理しています。

* [gem-firefox-45.6.0esr](https://github.com/webdino/meta-browser/tree/gem-firefox-45.6.0esr)
* [gem-firefox-45.9.0esr](https://github.com/webdino/meta-browser/tree/gem-firefox-45.9.0esr)
* [firefox-52.3esr](https://github.com/webdino/meta-browser/tree/gem-firefox-52.3.esr)
    * [OSSystems版](OSSystems/meta-browser)にはまだFirefox 52のレシピが存在しないため、独自にバージョンアップした版を用意しています。

B2Gをビルドできるようにしたブランチも存在しますが、upstreamで開発が終了しているため、当レシピもメンテナンスを終了しています。

* [b2g](https://github.com/webdino/meta-browser/tree/b2g)

## ビルド・設定手順

### NXP i.MX6

* [i.MX6 SABRE ビルド手順](Build-iMX6-SABRE)
* [Wandboard ビルド手順](Build-Wandboard)

### Renesas RZ/G1E

* [RZ/G1E StarterKit Yocto 1.6 ビルド手順](Build-RZ-G1E)
* [RZ/G1E StarterKit Yocto 2.0 ビルド手順](Build-RZ-G1E-Yocto2.0)
* [RZ/G1E StarterKit デバッグ手順](Debug-RZ-G1E)
* [RZ/G1E StarterKit 設定Tips](Build-RZ-G1E)

### Renesas RZ/G1M

* [iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) Yocto 1.6 ビルド手順](Build-RainboW-G20D-Q7)
* [iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) Yocto 2.0 ビルド手順](Build-RainboW-G20D-Q7-Yocto-2.0)
* [Armadillo-EVA 1500 ビルドTips](Build-Armadillo-EVA-1500)

### DragonBoard 410c

* [DragonBoard 410c ビルド手順](Build-DragonBoard-410c)

### Tips

* [Bitbake Tips](Tips-bitbake)

### 開発ボード

開発ボードの説明や入手方法などは [gecko-embedded リポジトリの Wiki ページ](https://github.com/webdino/gecko-embedded/wiki/Developer-Boards)をご覧ください。