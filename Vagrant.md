# Vagrantの設定

enju_leaf-1.1.0.rc12以降の仮想マシンは、[Vagrant Cloud](https://vagrantcloud.com/kosuke/enju_leaf_1.1.0_ubuntu)経由で入手できます。事前に[VirtualBox](https://www.virtualbox.org/wiki/Downloads)と[Vagrant](http://www.vagrantup.com/downloads.html) 1.6.3以降をインストールしておいてください。

```sh
$ mkdir enju
$ cd enju
$ vagrant init kosuke/enju_leaf_1.1.0_ubuntu
```

Vagrantfileの23行目を以下のように変更します。
（行頭の # を削除し、 guest: 80 を　guest: 8080 に変更します）
```
  config.vm.network "forwarded_port", guest: 8080, host: 8080
```

同様に、Vagrantfileの48行目〜54行目を以下のように変更します。
（48行目、53行目、54行目の行頭の # を削除します）
```
  config.vm.provider "virtualbox" do |vb|
  #   # Don't boot with headless mode
  #   vb.gui = true
  #
  #   # Use VBoxManage to customize the VM. For example to change memory:
    vb.customize ["modifyvm", :id, "--memory", "1024"]
  end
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