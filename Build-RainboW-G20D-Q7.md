# FirefoxおよびB2Gビルド手順（iWave RainboW-G20D Q7）

## BSPのビルド

ハードウェアに同梱のドキュメント通りの手順でビルドする。

ただし、RZ/G1E StarterKitの手順で示されている以下の手順が記されていない。
これを行わないと、Firefoxをビルドすることができない。

[Build-RZ-G1E#yoctoレシピのセットアップ](Build-RZ-G1E#yoctoレシピのセットアップ)より:
```
$ cd $WORK/poky
$ git checkout -b tmp yocto-1.6.1
$ git cherry-pick 17daa2ba6280304771c5fe52b94eb56f0c087490
$ git cherry-pick 8e0c54cd0e82ffe120f84f495101cd29e6fd06bf
```

## Firefoxのビルド

[Build-RZ-G1E#firefoxb2gのビルド方法](Build-RZ-G1E#firefoxb2gのビルド方法)と同様の手順でビルドできる。

## SDKのビルド

SDKのビルドも[RZ/G1E StarterKitの場合](Debug-RZ-G1E#デバッグ環境の構築)と同様だが、少しリビジョンが古く、ソースのダウンロードに失敗する。meta-renesasの以下の修正を適用すればビルドできるものと思われる(未確認)。

* https://github.com/renesas-rz/meta-renesas/commit/240b1c9a3af121ece08505ed07cf95e9584d40dc
* https://github.com/renesas-rz/meta-renesas/commit/7f04755f37e84d56fa253cb986f1e684b77a18cc
