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

```
$ bitbake -c devshell package-name
 (自動的にソースディレクトリに入るので編集する)
$ exit
$ bitbake -f -c compile package-name
$ bitbake package-name
```
