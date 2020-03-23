# RZ/G2 シリーズの FW のビルド

RZ/G2E Reference board (ek874) や RZ/G2M Reference board (hihope-rzg2m) 向け FW のビルド手順に関する情報です。

## ビルドに必要なファイル一式を入手

RZ/G2E 向けの VLP (BSP) のビルドに必要なファイルは [Renesas のサイト](https://www.renesas.com/jp/ja/products/rzg-linux-platform/rzg-marcketplace/verified-linux-package.html) で入手する。

- RZ/G Verified Linux Package for 64bit kernel
  - 公式ドキュメントとしてのビルド手順は VLP の各バージョンのリリースノート (例えば [VLP 1.0.2 のリリースノート r01tu0277ej0102-rz-g.pdf](https://www.renesas.com/jp/ja/doc/products/mpumcu/doc/rz/001/r01tu0277ej0102-rz-g.pdf) など) に書かれている
- RZ/G Multimedia Package for 64bit kernel

notice:
- 評価版は即時ダウンロード可能になるが、製品版は [Renesas Customer Hub](https://ja-support.renesas.com/) での申請ベースでの提供となっており入手まで数日かかる
- 評価版の場合は (RZ/G1 の時と同じなら) 起動後 3 時間で画面がフリーズする
- 画面出力は LVDS 推奨、HDMI は開発用という扱いで HDMI パッチが必要
- 従来 Github の [meta-renesas](https://github.com/renesas-rcar/meta-renesas) から入手していたがそちらではなくなっている

## RZ/G2 シリーズ用 FW のビルド (Gecko なし)

公式ドキュメントに記載の通りビルドすれば良い。

フルセットの手順ではないが、[meta-rzg2](https://github.com/renesas-rz/meta-rzg2) の README を見れば概ねビルド手順は把握することができる（ただしプロプライエタリなドライバは Marketplace から別途入手する必要がある）。

## Gecko 68 を含めたビルド

以下では公式ドキュメントの通り Ubuntu 16.04 を用いた場合の手順を記載する。他のディストリビューションでも依存パッケージを正しく準備することができればおそらくビルドは可能だと思われるが、確認はしていない。

公式ドキュメントの 3.1 の "(9) Download recipe files" 以降の手順について、以下の手順に読み替えること。

なお、Gecko 68 をインストールしようとしている FW が ek874 (RZ/G2E) 向けであっても、hihope-rzg2m (RZ/G2M) 向けであっても、以降の手順は同一で良い。

### GCC 7 のインストールとデフォルト GCC の切り替え

```
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install gcc-7 g++-7
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 10 \
      --slave /usr/bin/g++ g++ /usr/bin/g++-5
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 20 \
      --slave /usr/bin/g++ g++ /usr/bin/g++-7
```

### mozilla-central の bootstrap で必要なパッケージの追加

```
$ sudo apt-get update
$ sudo apt-get install \
    autoconf2.13 \
    build-essential \
    libasound2-dev \
    libcurl4-openssl-dev \
    libdbus-1-dev \
    libdbus-glib-1-dev \
    libgconf2-dev \
    libgtk-3-dev \
    libgtk2.0-dev \
    libpulse-dev \
    libx11-xcb-dev \
    libxt-dev \
    nasm \
    nodejs \
    openjdk-8-jdk-headless \
    python-dbus \
    python-dev \
    python-pip \
    python-setuptools \
    software-properties-common \
    unzip \
    uuid \
    wget \
    xvfb \
    yasm \
    zip
```

### mozilla-central の bootstrap の実行

```
$ cd $WORK
$ git clone --branch esr68 --depth 1 https://github.com/mozilla/gecko-dev.git
$ export SHELL
$ (cd gecko-dev && /bin/echo -e "2\n3\nY\nn\nn" | ./mach bootstrap)
```

実行後は gecko-dev ディレクトリは削除しても良い。

### meta レイヤのダウンロード

```
$ cd $WORK
$ git clone -b gem-firefox-68.0.0esr https://github.com/webdino/meta-browser.git
$ git clone https://github.com/meta-rust/meta-rust.git
$ git -C meta-rust checkout 9487b089ea4779c2b494b17b9254219226efa539
$ git clone -b rocko-again https://github.com/webdino/meta-clang.git
```

### meta レイヤの追加

```
$ cd $WORK/build
$ bitbake-layers -F add-layer $(pwd)/../meta-rust
$ bitbake-layers -F add-layer $(pwd)/../meta-clang
$ bitbake-layers -F add-layer $(pwd)/../meta-browser
```

### local.conf の編集

${WORK}/build/conf/local.conf に以下の内容を追加する。

```
IMAGE_INSTALL_append = " firefox "
IMAGE_INSTALL_append = " ttf-sazanami-gothic ttf-sazanami-mincho "
PACKAGECONFIG_append_pn-firefox = " openmax "
PACKAGECONFIG_append_pn-firefox = " webgl "
PACKAGECONFIG_append_pn-firefox = " gpu "

TARGET_CXXFLAGS_remove_toolchain-clang = " --stdlib=libc++"
TUNE_CCARGS_remove_toolchain-clang = " --rtlib=compiler-rt --unwindlib=libunwind --stdlib=libc++"
TUNE_FEATURES_remove_toolchain-clang = "cortexa57-cortexa53"

IMAGE_INSTALL_append = " pulseaudio-server "

BBMASK .= "|openssl_debian"

DISTRO_FEATURES_append = " x11"
```

BB_NO_NETWORK は 0 に設定する。

```
BB_NO_NETWORK = "0"
```

### ビルドを開始する

```
$ cd $WORK/build
$ bitbake core-image-weston
```

### WebGL2 の有効化

Gecko 68 では WebGL2 を有効化するためには X11 が使用可能な状態になっている必要がある。Wayland 環境では XWayland を有効にしておくことで WebGL2 の有効化が可能。

FW 内の /etc/xdg/weston/weston.ini の core セクションに、``xwayland=true`` を追加しておくこと。

```
[core]
xwayland=true
```

## Gecko 60 を含めたビルド

公式ドキュメントの手順そのままで良い。概ね以下の手順となる。

### 依存パッケージのインストール

```
$ apt-get update
$ apt-get install \
    autoconf2.13 \
    clang \
    clang-3.9 \
    llvm \
    llvm-3.9
```

### meta レイヤのダウンロード

```
$ cd $WORK
$ git clone -b firefox-60esr https://github.com/webdino/meta-browser.git
$ git clone https://github.com/meta-rust/meta-rust.git
$ git -C meta-rust checkout 4110f1d92af4dbcb73ed5ad6f18b25bd097451ae
```

### local.conf の編集

${WORK}/build/conf/local.conf に以下の内容を追加する。

```
HOSTTOOLS += "autoconf2.13 llvm-config-3.9"
IMAGE_INSTALL_append = " firefox "
IMAGE_INSTALL_append = " ttf-sazanami-gothic ttf-sazanami-mincho "
PACKAGECONFIG_append_pn-firefox = " egl "
PACKAGECONFIG_append_pn-firefox = " openmax "
PACKAGECONFIG_append_pn-firefox = " webgl "
PACKAGECONFIG_append_pn-firefox = " canvas-gpu "
PACKAGECONFIG_append_pn-firefox = " stylo "
IMAGE_INSTALL_append = " pulseaudio-server "

BBMASK .= "|openssl_debian"
```

BB_NO_NETWORK は 0 に設定する。

```
BB_NO_NETWORK = "0"
```

## Docker を使用したビルド

上記の環境・手順をほぼすべて含んだ Docker によるビルド環境が用意されている。

* https://github.com/anyakichi/docker-gecko-embedded-builder
* https://hub.docker.com/r/anyakichi/gecko-embedded-builder

hihope-rzg2m 向けの BSP-1.0.1-update1 + Gecko 68 の環境であれば、以下のようにビルドすることが可能。

```
$ mkdir hihope-rzg2m-101u1-esr68 && cd hihope-rzg2m-101u1-esr68
$ din anyakichi/gecko-embedded-builder:hihope-rzg2m-101u1-esr68
builder@hihope-rzg2m-101u1-esr68:/build$ extract
builder@hihope-rzg2m-101u1-esr68:/build$ setup
builder@hihope-rzg2m-101u1-esr68:/build/build$ build
```

extract 後にプロプライエタリドライバと HDMI 有効化パッチの適用だけは手動で行う必要があるので注意すること。その他詳細は README を参照のこと。

## ブート用 SD カードを作成
SDカードのデバイスファイルとマウント先を仮にそれぞれ `/dev/sdb` および `/mnt/sd` とする。環境に合わせて読み替えること。

パーティションの作成 (Linux)
```sh
$ sudo apt-get install gparted
$ sudo gparted /dev/sdb
(boot領域をfat32、システム領域をext3の2パーティションに割当)
```

パーティーションの作成 (macOS)
```sh
# まずディスクのリストを確認してターゲット sdcard の番号を確認 (ここでは disk2 とする)
diskutil list
# 2 パーティーションを FAT32 の 200MB と残りに分割
# MBR を指定しないと GPT などとなり u-boot で認識できないことがあるので注意！
diskutil partitionDisk disk2 2 MBR FAT32 BOOT 200MB FAT32 ROOTFS 0
# 出来たパーティーションのうち ext3 or ext4 にしたいものを確認
diskutil list
# rootfs パーティーションを ext3 or ext4 でフォーマット
sudo mkfs.ext3 /dev/disk2s3
```

SDカードにファイルをコピー (Linux)
```sh
sudo mkdir -p /mnt/boot
sudo mkdir -p /mnt/sd
sudo mount /dev/sdb1 /mnt/boot
sudo mount /dev/sdb2 /mnt/sd
# 対象ボードによってパス、ファイル名は読み替える。dtb は u-boot で指定するファイル名と一致させる
sudo cp "${WORK}/build/tmp/deploy/images/ek874/Image" /mnt/boot
sudo cp "${WORK}/build/tmp/deploy/images/ek874/Image-r8a774c0-ek874.dtb" /mnt/boot
# tar.bz2 ではなく xz ファイルの場合は tar -xJf オプションで展開する:
sudo tar -xjf "${WORK}/build/tmp/deploy/images/ek874/core-image-weston-es10-ek874.tar.bz2" -C /mnt/sd
sync
sudo umount /mnt/boot
sudo umount /mnt/sd
```

- 利用ボードに合わせて DTB ファイルを選択すること。特に RZ/G2E では CPU リビジョン (U-boot 起動メッセージに表示される) が 1.0 と 1.1 で異なるファイルを指定する。上記 Image-r8a774c0-es10-ek874.dtb は CPU v1.0 用であり、v1.1 には Image-r8a774c0-ek874.dtb を指定する。U-boot で読み込むファイル名との対応にも注意。
- Ubuntu などで自動マウントすると `/mnt/boot` などではなく `/media/username/boot` などにマウントされることに注意。
- macOS で ext3 or ext4 パーティーションの読み書きをサポートしている OSS ツールは存在しない (読み込みだけなら ext4fuse などで良い)。

## Weston の設定

RZ/G2E ではビルド後に `/etc/xdg/weston/weston.ini` を差し替えて画面解像度を指定する (RZ/G2E 公式サポートは 1280x720 であり FullHD 表示などは問題が生じることがあるので注意)

```
[core]
repaint-window=34
require-input=false
xwayland=true

[v4l2-renderer]
device=/dev/media0
device-module=vsp2

[output]
name=LVDS-2
mode=off

[output]
name=HDMI-A-1
mode=1280x720
```

WebGL2 のサポートが不要な場合は `xwayland=true` の指定は不要。

## シリアルコンソール接続

ブート設定を確認・変更するときのため、シリアルコンソールでアクセスできるようにする。
以下、GNU/Linux で `screen` を使用して接続する場合の例:

screenをインストール
```sh
$ sudo apt-get install screen
$ sudo screen /dev/ttyUSB0 115200
# 問題が無ければ、実機の電源投入後にコンソールに出力が表示される。
```

シリアルコンソール用のケーブルは壊れやすいので注意すること。最近の macOS では OS のセキュリティ制限で /dev/tty* として認識できずシリアルコンソールに繋げないので適当な VM の Ubuntu から接続する。但し Virtualbox の Ubuntu はシリアルコンソール接続時にフリーズすることがあるなど不安定なため注意 (適当な Linux マシン用意した方が早い)。

## Firefox/WebViewer の起動

起動時の環境変数の指定などについては [Tips ページ](Tips-RZ-G2) を参照。

## Tanzanite デモ

サンプルHTMLコンテンツ「gem-tanzanite」をインストールしたい場合は、以下の手順を行う。

meta-gecko-embeddedのclone
```sh
$ git clone https://github.com/webdino/meta-gecko-embedded.git 
```

レイヤーを追加する。ビルドディレクトリ（${WORK}/build）のconf/bblayers.confに以下を追加する。
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-demo "
```

gem-tanzaniteの起動イメージへの追加。ビルドディレクトリ（${WORK}/build）のconf/local.confに以下を追加する。
```
IMAGE_INSTALL_append = " gem-tanzanite " 
```

以上の設定でrootfsイメージを再ビルドする。

```
$ cd ${WORK}/build
$ bitbake core-image-weston
```

## WPT テスト

WPT テストを行いたいときは動画・音声コーデックが必要なので ffmpeg を追加し、pulseaudio-server を使って PulseAudio で音声再生が可能なようにする。

```
IMAGE_INSTALL_append = " ffmpeg "
IMAGE_INSTALL_append = " pulseaudio-server "
```

以上の設定でrootfsイメージを再ビルドする。

```
$ cd ${WORK}/build
$ bitbake core-image-weston
```

`/usr/lib/firefox/defaults/pref/openmax.js` に以下の行を追加して、OpenMAXモジュールが優先してvideoタグの動画・音声を処理するのを防ぐ。

```
pref("media.omx.enabled", false);
```

PulseAudioはsystemctl経由で強制的に立ち上げることができる。

```
# systemctl --user start pulseaudio
```

使用するオーディオデバイスを変更するには、pactlコマンドでデバイス名を確認した後、設定ファイルに書き込む。

sinkデバイスの名前を調べる:

```
# pactl list sinks | grep Name
        Name: alsa_output...
```

set-default-sinkにデバイスの名前(ここでは alsa_output...)を与え、pulseaudioを再起動する:

```
# echo "set-default-sink alsa_output..." >> /etc/pulse/default.pa
# systemctl --user restart pulseaudio
```

Firefoxを立ち上げ、about:support を開く。
Audio Backendで`remote`の表示となっていれば音声バックエンドはPluseAudioを使用している。

## 参考資料

- [Si Linux の RZ/G2E (ek874/cat874) 向け Yocto ビルド手順説明](https://www.si-linux.co.jp/catwiki/index.php?CAT874_yocto_v102)