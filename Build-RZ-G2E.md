# RZ/G2E RZ/G2E Reference board (ek874) 向けのビルド

TODO: こちらのページはまだ執筆中です。ビルドしながら手順書を書いていきましょう。

## ビルドに必要なファイル一式を入手

RZ/G2E 向けの VLP (BSP) のビルドに必要なファイルは [Renesas Marketplace の Linux パッケージ](https://mp.renesas.com/ja-jp/rzg/marketplace/linux_package/index.html) で入手する。

- RZ/G Verified Linux Package for 64bit kernel
  - 公式ドキュメントとしてのビルド手順は r01tu0277ej0100-rz-g.pdf に書かれている
- RZ/G Multimedia Package for 64bit kernel

notice:
- 評価版は即時ダウンロード可能になるが、製品版は申請ベースとなっており誰でも入手できるものではない＆入手まで数日かかる
- 評価版の場合は (RZ/G1 の時と同じなら) 起動後 3 時間で画面がフリーズする
- 画面出力は LVDS 推奨、HDMI は開発用という扱いで HDMI パッチが必要
- 従来 Github の [meta-renesas](https://github.com/renesas-rcar/meta-renesas) から入試していたがそちらではなくなっている

## ビルド環境のセットアップ

1. Ubuntu 16.04を適当なビルドマシンにインストール
2. 必要なパッケージをインストール

```sh
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat

#  Firefoxのビルドにautoconf2.13が追加で必要
$ sudo apt-get install autoconf2.13

# Styloのビルドにclang, llvmが追加で必要
$ sudo apt-get install clang llvm clang-3.9 llvm-3.9
```

## Yocto レシピのセットアップ

... need to write here ...

## Gecko レシピのセットアップ、ビルド

... need to write here ...

Gecko のビルドに関するオプション類についての最新・詳細情報はレシピに記載しているものを参照:
- Gecko 60 ESR https://github.com/webdino/meta-browser/tree/firefox-60esr/recipes-browser/firefox
- OSSystem の Upstream https://github.com/OSSystems/meta-browser/tree/master/recipes-browser/firefox

## ブート用 SD カードを作成
SDカードのデバイスファイルとマウント先を仮にそれぞれ/dev/sdbおよび/mnt/sdとする。環境に合わせて読み替えること。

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
# 2 パーティーションを FAT32 の 100MB と残りに分割
diskutil partitionDisk disk2 2 FAT32 BOOT 100MB FAT32 ROOTFS 0
# 出来たパーティーションのうち ext3 or ext4 にしたいものを確認
diskutil list
# rootfs パーティーションを ext3 or ext4 でフォーマット
sudo mkfs.ext3 /dev/disk2s3
```

SDカードにファイルをコピー
```sh
sudo mkdir -p /mnt/boot
sudo mkdir -p /mnt/sd
sudo mount /dev/sdb1 /mnt/boot
sudo mount /dev/sdb2 /mnt/sd
## 次の 3 行は ek874 でビルドしたときの記述に要変更:
sudo cp "${WORK}/build/tmp/deploy/images/ebisu/Image" /mnt/boot
sudo cp "${WORK}/build/tmp/deploy/images/ebisu/Image-r8a77990-ebisu-4d.dtb" /mnt/boot/Image-r8a77990-ebisu-4d.dtb
sudo tar -xjf "${WORK}/build/tmp/deploy/images/ebisu/core-image-weston-ebisu.tar.bz2" -C /mnt/sd
sync
sudo umount /mnt/boot
sudo umount /mnt/sd
```

## シリアルコンソール接続

ブート設定を確認・変更するときのため、シリアルコンソールでアクセスできるようにする。
以下、GNU/Linuxでscreenを使用して接続する場合の例:

screenをインストール
```sh
$ sudo apt-get install screen
$ sudo screen /dev/ttyUSB0 115200
# 問題が無ければ、実機の電源投入後にコンソールに出力が表示される。
```

シリアルコンソール用のケーブルは壊れやすいので注意すること。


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

