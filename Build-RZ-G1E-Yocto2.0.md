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
