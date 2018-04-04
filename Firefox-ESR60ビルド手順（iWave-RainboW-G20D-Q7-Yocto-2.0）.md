[Firefoxビルド手順（iWave RainboW-G20D Q7 Yocto-2.0）](https://github.com/webdino/meta-browser/wiki/Build-RainboW-G20D-Q7-Yocto-2.0) のFirefoxのビルド方法を以下のように読み替えてbitbakeする

## Firefoxのビルド方法

meta-gecko-embedded、meta-browser（Gecko Embedded版）及びmeta-rust（Gecko Embedded版）をcloneする。
```
$ cd ${WORK}
$ git clone -b jethro-esr60 https://github.com/webdino/meta-gecko-embedded.git
$ git clone -b firefox-60-wip-with-meta-rust https://github.com/webdino/meta-browser.git
# XXX: 正式な置き場所が確定したら移す
$ git clone -b jethro-14.0.1_rust_1.24.1 https://github.com/cosmo0920/meta-rust.git
```

ビルドディレクトリ（${WORK}/build）のconf/bblayers.confに以下を追加する。
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-poky-jethro "
BBLAYERS += " ${TOPDIR}/../meta-browser "
BBLAYERS += " ${TOPDIR}/../meta-rust "
```