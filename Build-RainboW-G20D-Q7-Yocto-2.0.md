編集中...

## Firefoxのビルド方法

meta-gecko-embeddedおよびmeta-browser（Gecko Embedded版）をcloneする。
```
$ cd ${WORK}
$ git clone https://github.com/webdino/meta-gecko-embedded.git
$ git clone -b firefox-52.3esr https://github.com/webdino/meta-browser.git
```

ビルドディレクトリ（${WORK}/build）のconf/bblayers.confに以下を追加する。
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-poky-jethro "
BBLAYERS += " ${TOPDIR}/../meta-browser "
```

ビルドディレクトリのconf/local.confに以下を追加する。
```
IMAGE_INSTALL_append = " firefox "
IMAGE_INSTALL_append = " ttf-sazanami-gothic ttf-sazanami-mincho "
```

また、

```
DISTRO_FEATURES_remove = "x11"
```

となっている箇所を

```
DISTRO_FEATURES_append = "x11"
```

に変更する。

差分:

```diff
-DISTRO_FEATURES_remove = "x11"
+DISTRO_FEATURES_append = "x11"
```

GPUアクセラレーションを有効化したい場合は、local.confに以下を追加する
（注: 現状では強制的にフルスクリーンになる制限がある）。

```
PACKAGECONFIG_append_pn-firefox = " egl "
```

OpenMAXによるH.264再生のアクセラレーションを有効化したい場合は、local.confに以下を追加する。
```
PACKAGECONFIG_append_pn-firefox = " openmax "
```

WebGLを有効化したい場合は、local.confに以下を追加する
（注: 現状では800x600を超えるcanvasを使用すると正しく描画されない問題がある）。

```
PACKAGECONFIG_append_pn-firefox = " webgl "
```

Canvas（2dcontext）のアクセラレーションを有効化したい場合は、local.confに以下を追加する
（注: 現状では800x600を超えるcanvasを使用すると正しく描画されない問題がある）。

```
PACKAGECONFIG_append_pn-firefox = " canvas-gpu "
```

以上の設定でrootfsイメージを再ビルドする。
```
$ cd ${WORK}/build
$ bitbake core-image-weston
```

ビルドされたウェブブザウザは、実機上で以下のコマンドを入力することで起動することができる。

```
# firefox
```


## デモHTMLコンテンツ

以下の設定を追加してcore-image-westonをビルドすると、HEMS（Home Energy Management System）をイメージしたデモHTMLコンテンツ[gem-tanzanite](https://github.com/gem-tanzanite/gem-tanzanite.github.io)をブートイメージに含めることができる
（注: 本コンテンツはタッチパネルが無いと操作できないが、2017-09-26現在、同BSPはタッチパネルをサポートしていない）。

conf/bblayers.conf:
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-demo "
```

cont/local.conf:
```
IMAGE_INSTALL_append = " gem-tanzanite "
```

実機上で以下のコマンドを入力することで、ウェブブラウザ及び同HTMLコンテンツを起動することができる。

```
# gem-tanzanite
```

また、以下の設定を含めてブートイメージをビルドすると、同デモコンテンツがシステム起動時に自動起動する。

cont/local.conf:
```
IMAGE_INSTALL_append = " gem-tanzanite-init "
```
