# Vagrantの設定

enju_leaf-1.1.0.rc12以降の仮想マシンは、[Vagrant Cloud](https://vagrantcloud.com/kosuke/enju_leaf_1.1.0_ubuntu)経由で入手できます。事前に[VirtualBox](https://www.virtualbox.org/wiki/Downloads)と[Vagrant](http://www.vagrantup.com/downloads.html) 1.6.3以降をインストールしておいてください。

仮想マシンの設定ファイルを用意します。
```sh
$ git clone https://github.com/next-l/enju_leaf_vm.git
$ cd enju_leaf_vm
$ git checkout master
```

仮想マシンを起動します。
```sh
$ vagrant up
```
（はじめて vagrant up するときは多少時間がかかります）

WebブラウザでNext-L Enjuを開きます。URLは以下のようになります。
```
http://（自分のコンピュータのIPアドレス）:8080
```
Next-L Enjuの管理者のユーザ名はadmin、初期パスワードはadminpasswordです。

アップデートやメンテナンスを行うには、以下のようにして仮想マシンにログインしてください。
```sh
$ vagrant ssh
```