ホストはredhat系を想定しています。 1.1系を例としています。 1.2系でも確認済みです。

# イメージの入手
[[http://www.next-l.jp/?page=VM]]を参照して.zipファイルを入手してください。
```sh
$ wget http://www.next-l.jp/download/vm/enju_leaf_1.1.0.virtualbox.zip
```

# イメージの変換
入手した.zipファイルを展開します。
```sh
$ unzip enju_leaf_1.1.0.virtualbox.zip
```
イメージを変換します。
```sh
$ cd enju_leaf_vm_default_1447225364001_72894
$ qemu-img convert -f vmdk box-disk1.vmdk -O raw box-disk1.vmdk.img
```

# 仮想ゲストの作成
## GUI
virt-managerを起動します(root権限が必要な場合があります)。
```sh
# virt-manager
```
virt-managerのメニューから、

1. 「新しい仮想マシンの作成」アイコンクリック、
2. -> windowがオープンする

  1. 仮想ゲスト名の決定(仮にenju)
  2. 「既存のディスクイメージをインポート」を選択、変換したイメージを選択
  3. 以降、メニューに従って必要な情報を入力

3. 必要に応じて仮想ゲストにlogin、設定を行う

仮想ゲストが作成されれば、virt-managerは終了して構いません。
ゲストを選択して「実行」すれば起動します。

## CLI
未稿

# 仮想ゲストの起動
## GUI
```sh
# virt-manager
```
ゲスト"enju"を選択して「実行」すれば起動します。

## CLI
仮想ゲスト名が"enju"の場合
```sh
# virsh start enju
```

# サービスの起動確認
ホスト側から確認:
```sh
$ w3m <仮想ゲストのURL>
```
仮想ゲストにloginして確認
```
$ ssh vagrant@<仮想ゲストのIPアドレス>
[enju] $ w3m 127.0.0.1
```

# 仮想ホストサーバーからenjuをサービスする
仮想ホストのapacheのリダイレクト(proxy)機能を利用して、ホストのサービスを仮想ゲストのサービスに置き換えます。

1. ホストにhttpdがインストールされているか確認、インストールされていない場合はhttpdをインストール
2. 設定ファイルの変更
  - ファイル: /etc/httpd/conf/httpd.conf

  以下の2行を追加(ipアドレスはホストから見える仮想マシンのipアドレス)
  ```
  ProxyPass / http://192.168.122.138/
  ProxyPassReverse / http://192.168.122.138/
  ```

3. ホストのhttpdをリスタート
4. enjuを起動

ホストにアクセスすると、enjuのサービスが見える。

# うまくいかない場合は
- VMをインストールできない、起動できない
  - SELinux
  ```
  setenforce 0 #offにしてみる
  ```
  - libvertd
  ```
  service restart libvirtd #リスタート
  ```
- インターフェイスがUPしない
  - インターフェイス名が異なる
    /etc/network/interfaces を変更 (dmesg を参考にする)
