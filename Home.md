# このリポジトリについて

このリポジトリではFirefox 45ESRとB2GのYoctoレシピを提供しています。

## ブランチ

WebブラウザのYoctoレシピとしては[OSSystems/meta-browser](https://github.com/OSSystems/meta-browser)がメジャーですので、将来的にそこに取り込んでもらうことを目論んでいます。このため、Firefox 45ESRとB2Gはそれぞれ別ブランチで管理しています。

現在は以下のブランチが存在しています。

* [firefox-45.0esr](https://github.com/mozilla-japan/meta-browser/tree/firefox-45.0esr)
* [b2g](https://github.com/mozilla-japan/meta-browser/tree/b2g)
* [firefox-45.0esr-egl](https://github.com/mozilla-japan/meta-browser/tree/firefox-45.0esr-egl)
    * 主にi.MX6向けにEGLを有効化したブランチ。将来的には設定を別レシピに分離して本ブランチは削除予定。
* [b2g-egl](https://github.com/mozilla-japan/meta-browser/tree/b2g-egl)
    * 主にi.MX6向けにEGLを有効化したブランチ。将来的には設定を別レシピに分離して本ブランチは削除予定。
* [firefox-45.0esr-add-wayland-patches](https://github.com/mozilla-japan/meta-browser/tree/firefox-45.0esr-add-wayland-patches)
    * Wayland用パッチを加えたブランチ。firefox-45.0esrブランチに統合したので削除予定です。
    * 現時点ではルネサスRZ/G1Eでのみ動作を確認しています。

## ビルド・設定手順

### NXP i.MX6

* [i.MX6 SABRE ビルド手順](Build-iMX6-SABRE)
* [Wandboard ビルド手順](Build-Wandboard)

### Renesas RZ/G1E

* [RZ/G1E StarterKit ビルド手順](Build-RZ-G1E)
* [RZ/G1E StarterKit デバッグ手順](Debug-RZ-G1E)
* [RZ/G1E StarterKit 設定Tips](Build-RZ-G1E)

### Tips

* [Bitbake Tips](Tips-bitbake)

### 開発ボード

開発ボードの説明や入手方法などは [gecko-embedded リポジトリの Wiki ページ](https://github.com/mozilla-japan/gecko-embedded/wiki/Developer-Boards)をご覧ください。