# Vagrantの設定

enju_leaf-1.1.0.rc12以降の仮想マシンは、[Vagrant Cloud](https://vagrantcloud.com/kosuke/enju_leaf_1.1.0_ubuntu)経由で入手できます。事前に[VirtualBox](https://www.virtualbox.org/wiki/Downloads)と[Vagrant](http://www.vagrantup.com/downloads.html) 1.6.3以降をインストールしておいてください。

# 仮想マシンの起動

## Unix系OSの場合

仮想マシンの設定ファイルを用意します。
```sh
$ wget https://github.com/next-l/enju_leaf_vm/archive/1.1.0.rc12.zip
$ unzip enju_leaf_vm-1.1.0.rc12.zip
$ cd enju_leaf_vm-1.1.0.rc12
```

仮想マシンを起動します。初めて実行するときは多少時間がかかります。

```sh
$ vagrant up
```

## Windowsの場合

以下のWebページから、最新バージョンのzipファイルをダウンロードします。
https://github.com/next-l/enju_leaf_vm/releases

ダウンロードしたファイルを展開し、enju_leaf.batファイルをダブルクリックします。

# アプリケーションを開く

WebブラウザでNext-L Enjuを開きます。URLは以下のようになります。
```
http://localhost:8080
```

Next-L Enjuの管理者のユーザ名はadmin、初期パスワードはadminpasswordです。

アップデートやメンテナンスを行うには、以下のようにして仮想マシンにログインしてください。
```sh
$ vagrant ssh
```