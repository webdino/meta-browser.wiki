# Firefox 45ESRおよびB2Gビルド手順（iWave RainboW-G20D Q7）

## BSPのビルド

ハードウェアに同梱のドキュメント通りの手順でビルドする。
または、現在はパッチが[meta-renesas](https://github.com/renesas-rz/meta-renesas/tree/master/meta-rzg1)にマージされているようなので、http://elinux.org/RZ-G/Boards/Yocto の手順でボード名を`iwg20m`とすることでもビルドできる。

ただし、Firefoxをビルドするためには以下の手順を追加で行う必要がある。

[Build-RZ-G1E#yoctoレシピのセットアップ](Build-RZ-G1E#yoctoレシピのセットアップ)より:
```
$ cd $WORK/poky
$ git checkout -b tmp yocto-1.6.1
$ git cherry-pick 17daa2ba6280304771c5fe52b94eb56f0c087490
$ git cherry-pick 8e0c54cd0e82ffe120f84f495101cd29e6fd06bf
```

## Firefoxのビルド

[Build-RZ-G1E#firefoxb2gのビルド方法](Build-RZ-G1E#firefoxb2gのビルド方法)と同様の手順でビルドできる。

## デモHTMLコンテンツ

以下の設定を追加してcore-image-westonをビルドすると、HEMS（Home Energy Management System）をイメージしたデモHTMLコンテンツ[gem-tanzanite](https://github.com/gem-tanzanite/gem-tanzanite.github.io)を自動起動することができる。

conf/bblayers.conf:
```
BBLAYERS += " ${TOPDIR}/../meta-gecko-embedded/meta-demo "
```

cont/local.conf
```
IMAGE_INSTALL_append = " gem-tanzanite-init "
```

## SDKのビルド

SDKのビルドも[RZ/G1E StarterKitの場合](Debug-RZ-G1E#デバッグ環境の構築)と同様だが、少しリビジョンが古く、ソースのダウンロードに失敗する。meta-renesasの以下と同様の修正でビルドできる。

* https://github.com/renesas-rz/meta-renesas/commit/240b1c9a3af121ece08505ed07cf95e9584d40dc
* https://github.com/renesas-rz/meta-renesas/commit/7f04755f37e84d56fa253cb986f1e684b77a18cc
