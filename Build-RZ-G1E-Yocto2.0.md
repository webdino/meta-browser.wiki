# Firefoxビルド手順（ルネサスRZ/G1E Yocto-2.0）

正式版ではなくお試し版と思われるが、RZ/G用YoctoレシピにYocto-2.0対応版ブランチが作成されているので、Firefoxのビルド方法をまとめておく。

## BSPのビルド

### 情報源

* http://elinux.org/RZ-G/Boards/Yocto_2.0

BSPのビルドについては基本的に上記の通り行えば良い。
以下、2017-01-20時点でのビルド例を示す。

### ビルド環境のセットアップ

1. Ubuntu 14.04を適当なビルドマシンにインストール
2. 必要なパッケージをインストール
```

$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
     build-essential chrpath socat

# Firefoxのビルドにautoconf2.13が追加で必要
$ sudo apt-get install autoconf2.13
```

## Yoctoレシピのセットアップ

各リポジトリのcloneおよびcheckout
```
$ export WORK=${HOME}/Projects/rz-g1-bsp
$ mkdir -p $WORK/proprietary
$ cd $WORK

$ git clone git://git.yoctoproject.org/poky
$ git clone git://git.openembedded.org/meta-openembedded
$ git clone git://git.linaro.org/openembedded/meta-linaro.git
$ git clone -b yocto_2.0 https://github.com/renesas-rz/meta-renesas.git
```

```
$ cd $WORK/poky
$ git checkout -b tmp 3b223f75eec1738fbc913858e8e11c8305e3edcb

$ cd $WORK/meta-openembedded
$ git checkout -b tmp dc5634968b270dde250690609f0015f881db81f2

$ cd $WORK/meta-linaro
$ git checkout -b tmp 12993e6bc8658ee37d303d8d59007f8dd9ab2b30
```

ただし、2017年5月29日現在で公開されているmeta-renesasにはgst-plugins-badのレシピに問題があり、環境によってはビルドができないことがある。ビルドが出来ない場合は以下の修正版を代わりに使用する（upstreamには[報告済み](https://github.com/renesas-rz/meta-renesas/pull/5)）。

```
git clone -b yocto_2.0-fix-gst-plugins-bad-build-issue https://github.com/ashie/meta-renesas.git
```


続いて、プロプライエタリドライバのセットアップ。
以下からそれぞれ$WORK/proprietaryにダウンロード。

* https://www.renesas.com/en-us/software/D6000548.html
* https://www.renesas.com/en-us/software/D6000544.html

上記の中身をソースツリー内にコピー。

```
$ cd $WORK/proprietary
$ unzip RZG_Series_Evaluation_Software_Package_for_Linux-20161011.tar.gz.zip
$ unzip RZG_Series_Evaluation_Software_Package_of_Linux_Drivers-20161011.tar.gz.zip

$ cd $WORK/meta-renesas/meta-rzg1
$ ./copy_gfx_software_skrzg1e.sh ../../proprietary
$ ./copy_mm_software_lcb.sh ../../proprietary
```

### BSPのビルド: Waylandの場合

シェル環境のセットアップ・設定ファイルのコピー

```
$ cd $WORK
$ source poky/oe-init-build-env build-wayland (ビルドディレクトリをbuild-waylandとする)
$ cp ../meta-renesas/meta-rzg1/templates/skrzg1e/bblayers.conf ./conf
$ cp ../meta-renesas/meta-rzg1/templates/skrzg1e/local-wayland.conf ./conf/local.conf
```

ビルド
```
$ bitbake core-image-weston
```
