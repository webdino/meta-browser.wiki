[Firefoxビルド手順（iWave RainboW-G20D Q7 Yocto-2.0）](https://github.com/webdino/meta-browser/wiki/Build-RainboW-G20D-Q7-Yocto-2.0) のビルド環境のセットアップとFirefoxのビルド方法を以下のように読み替えてbitbakeする

### ビルド環境のセットアップ

1. Ubuntu 16.04を適当なビルドマシンにインストールする
2. 必要なパッケージをインストールする

```
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
     build-essential chrpath socat libsdl1.2-dev

# Firefoxのビルドにautoconf2.13が追加で必要
$ sudo apt-get install autoconf2.13
# Styloのビルドにclang, llvmが追加で必要
$ sudo apt-get install clang llvm clang-3.9 llvm-3.9
```

## Firefoxのビルド方法

meta-gecko-embedded、meta-browser（Gecko Embedded版）及びmeta-rust（Gecko Embedded版）をcloneする。
```
$ cd ${WORK}
$ git clone -b jethro-esr60 https://github.com/webdino/meta-gecko-embedded.git
$ git clone -b firefox-60-wip-with-meta-rust https://github.com/webdino/meta-browser.git
$ git clone -b jethro-14.0.1_rust_1.24.1 https://github.com/webdino/meta-rust.git
```

ビルドディレクトリ（${WORK}/build）のconf/bblayers.confに以下を追加する。
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-poky-jethro "
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-poky-rust "
BBLAYERS += " ${TOPDIR}/../meta-browser "
BBLAYERS += " ${TOPDIR}/../meta-rust "
```