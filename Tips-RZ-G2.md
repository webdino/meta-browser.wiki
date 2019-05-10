# RZ/G2 利用時の Tips
[Tips RZ G1](Tips-RZ-G1) ページも参照

## ネットワーク

Ebisu ボードの標準ビルドではネットワークがデフォルトで mask されて無効になっているので有効化する

```
systemctl unmask networking
systemctl start networking
systemctl enable networking
```

IPv4 アドレスを取ってくれない場合は /etc/systemd/network/wired.network ファイルを次の内容で作成:

```
[Match]
Name=eth0

[Network]
DHCP=ipv4
```

有効化して eth0 の inet に IPv4 アドレスが設定されることを確認する。
```sh
systemctl enable systemd-networkd
systemctl start systemd-networkd
ip addr
```

##