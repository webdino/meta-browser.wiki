# デバッグ手順（ルネサス RZ/G1E）

## gdbでのリモートデバッグ方法

### 情報源

* http://www.yoctoproject.org/docs/1.4.2/dev-manual/dev-manual.html#platdev-gdb-remotedebug

### デバッグ環境の構築

ブートイメージの作成までは[FirefoxおよびB2Gビルド手順（ルネサスRZ G1E）](FirefoxおよびB2Gビルド手順（ルネサスRZ G1E）)参照。
ブートイメージを作成する際、conf/local.confを以下のようにしてデバッグツールとデバッグシンボルを入れておくと良い:

```
IMAGE_INSTALL_append = " firefox firefox-dbg b2g b2g-dbg gaia gaia-tv "
IMAGE_INSTALL_append = " ttf-sazanami-gothic ttf-sazanami-mincho "
EXTRA_IMAGE_FEATURES_append = " tools-debug "
```

次に、ホスト用のGDBをビルドする
```
$ bitbake gdb-cross
```

rootfsイメージをPC上の適当なディレクトリに展開する（以下の例はWayland）。
```
$ cd ${WORK}/build-wayland/tmp/deploy
$ mkdir rootfs
$ cd rootfs
$ tar xvf ../images/skrzg1e/core-image-weston-skrzg1e.tar.bz2
```

### デバッグ手順

実機でgdbserverを起動する
```
$ gdbserver localhost:12345 /usr/bin/firefox
```

PC上の上記sysrootディレクトリでgdbを起動
```
$ ../../sysroots/x86_64-linux/usr/bin/cortexa7hf-vfp-neon-poky-linux-gnueabi/arm-poky-linux-gnueabi-gdb usr/lib/firefox-45.0/firefox
```

gdbserverに接続し、firefoxの実行を継続
```
(gdb) set sysroot .
(gdb) target remote [実機のIPアドレス]:12345
(gdb) conitnue
```

あとはローカルの時と同じようにデバッグする。

### 参考情報: SDKの構築

Yoctoではビルド環境を持たない開発者向けにSDKパッケージを構築することができる。
以下の手順で、ホストPC用のビルド・デバッグツールと、rootfsをまとめたパッケージが作成される。

```
$ bitbake -c populate_sdk core-image-weston
```

...のだが、手元のRZ/G1E用ビルド環境で上記を実行するとエラーが発生し、まだ作成できていない。
