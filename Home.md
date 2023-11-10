**Gecko Embedded プロジェクトの最新情報は [プロジェクトサイト](https://gecko-embedded.org/) をご覧ください。**   
(本 Wiki での情報更新については基本的には終了しました)


# このリポジトリについて

このリポジトリではGecko（Firefox）のYoctoレシピを提供しています。Gecko (Firefox) を組み込み向けに移植するプロジェクト全体については [Gecko Embedded リポジトリ](https://github.com/webdino/gecko-embedded) を参照してください。

## ブランチ

WebブラウザのYoctoレシピとしては[OSSystems/meta-browser](https://github.com/OSSystems/meta-browser)がメジャーですので、成果は随時同レシピにフィードバックしています。

最新の開発版は以下のブランチで管理しています。[OSSystems版](https://github.com/OSSystems/meta-browser)をベースにWayland対応や各種アクセラレーション有効化パッチ、バグ修正パッチ等を追加しています。ブランチ命名規則については [gecko-embedded/issues/92](https://github.com/webdino/gecko-embedded/issues/92) を参照。

* 開発中のバージョンブランチ
  * [firefox-78-wip](https://github.com/webdino/meta-browser/tree/firefox-78-wip)
* 過去バージョン向けブランチ
  * [gem-firefox-68.0.0esr](https://github.com/webdino/meta-browser/tree/gem-firefox-68.0.0esr)
  * [firefox-60esr](https://github.com/webdino/meta-browser/tree/firefox-60esr)
  * [firefox-52esr](https://github.com/webdino/meta-browser/tree/firefox-52esr)
    * [firefox-52.6esr](https://github.com/webdino/meta-browser/tree/firefox-52.6esr)
  * [gem-firefox-45.9.0esr](https://github.com/webdino/meta-browser/tree/gem-firefox-45.9.0esr)

## ビルド・設定手順

### Renesas RZ/G2 シリーズ
* [Firefox 68/78 on RZ/G2 Reference Board ビルド手順](https://github.com/webdino/meta-browser/wiki/Build-RZ-G2)

### Renesas RZ/G1M

* [Firefox 60ESR on iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) Yocto 2.0 ビルド手順](Firefox-ESR60ビルド手順（iWave-RainboW-G20D-Q7-Yocto-2.0）)
* [Firefox 52ESR on iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) Yocto 2.0 ビルド手順](Build-RainboW-G20D-Q7-Yocto-2.0)
* [Firefox 45ESR on iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7) Yocto 1.6 ビルド手順](Build-RainboW-G20D-Q7)
* [Armadillo-EVA 1500 ビルドTips](Build-Armadillo-EVA-1500)

### Renesas RZ/G1E

* [Firefox 52ESR on RZ/G1E StarterKit Yocto 2.0 ビルド手順](Build-RZ-G1E-Yocto2.0)
* [Firefox 45ESR on RZ/G1E StarterKit Yocto 1.6 ビルド手順](Build-RZ-G1E)
* [RZ/G1E StarterKit デバッグ手順](Debug-RZ-G1E)
* [RZ/G1E StarterKit 設定Tips](Build-RZ-G1E)

### Renesas R-Car Gen3

* [Firefox 60ESR on R-Car M3 StarterKit Yocto 2.4 ビルド手順](Build-RCar-Gen3-Yocto2.4)
* [Firefox 52ESR on R-Car M3 StarterKit Yocto 2.1 ビルド手順](Build-RCar-Gen3-Yocto2.1)

### NXP i.MX6

* [Firefox 45ESR on i.MX6 SABRE ビルド手順](Build-iMX6-SABRE)
* [Firefox 45ESR on Wandboard ビルド手順](Build-Wandboard)

### Tips

* [Tips Pages (gecko-embedded)](https://github.com/webdino/gecko-embedded/wiki/Tips-Pages)
* [Bitbake Tips](Tips-bitbake)

### 開発ボード

開発ボードの説明や入手方法などは [gecko-embedded リポジトリの Wiki ページ](https://github.com/webdino/gecko-embedded/wiki/Developer-Boards)をご覧ください。