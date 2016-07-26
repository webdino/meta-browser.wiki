# bitbakeの小ネタ集

## パッケージビルド時の環境変数一覧を見る

```
$ bitbake -e package-name
```

## タスク一覧を見る

```
$ bitbake -c listtasks package-name
```

## ソースコードを直接編集してテスト用のパッケージを作成する

変更点を管理しづらくなるので多用は禁物だが、ちょっとした実験には便利。

```
$ bitbake -c devshell package-name
 (自動的にソースディレクトリに入るので編集する)
$ exit
$ bitbake -f -c compile package-name
$ bitbake package-name
```

tmp/deply/以下にできるパッケージを実機にインストールする。