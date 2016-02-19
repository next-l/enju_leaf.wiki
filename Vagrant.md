# Vagrantの設定

enju_leaf-1.1.0.rc12以降の仮想マシンは、[Vagrant Cloud](https://vagrantcloud.com/next-l)経由で入手できます。事前に[VirtualBox](https://www.virtualbox.org/wiki/Downloads)と[Vagrant](http://www.vagrantup.com/downloads.html) 1.7.4以降をインストールしておいてください。

# 仮想マシンの起動

## Unix系OSの場合

仮想マシンの設定ファイルを用意します。
```sh
$ wget https://github.com/next-l/enju_leaf_vm/archive/1.1.0.rc20.zip
$ unzip enju_leaf_vm-1.1.0.rc20.zip
$ cd enju_leaf_vm-1.1.0.rc20
```

仮想マシンを起動します。初めて実行するときは多少時間がかかります。

```sh
$ vagrant up
```

### vagrantでなくqemu-kvm、virt-managerを使う場合

イメージを変換します。
```sh
$ qemu-img convert -f vmdk box-disk1.vmdk -O raw box-disk1.vmdk.img
```
virt-managerを起動します。
```sh
$ virt-manager
```

virt-managerのメニューから、新規に仮想ゲストを作成してください。

インストールの方法は、「新規のディスクイメージをインポート」を選択し、イメージには先ほど変換したイメージを使用してください。

## Windowsの場合

以下のWebページから、最新バージョンのzipファイルをダウンロードします。
https://github.com/next-l/enju_leaf_vm/releases

ダウンロードしたファイルを展開し、enju_leaf.batファイルをダブルクリックします。初めて実行するときは多少時間がかかります。

# アプリケーションを開く

Webブラウザで http://localhost:8080 を開いてください。

Next-L Enjuの管理者のユーザ名はadmin もしくは　enjuadmin、初期パスワードはadminpasswordです。

アップデートやメンテナンスを行うには、以下のようにして仮想マシンのコンソールにログインしてください。
```sh
$ vagrant ssh
```

Windowsの場合は、[TeraTerm](http://ttssh2.sourceforge.jp)や[PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/)で、localhostのTCP2222番に接続してください。

コンソールにログインした後のEnjuは、以下の手順で停止と起動を行います。
```sh
$ sudo enju_leaf stop # 停止
$ sudo enju_leaf start # 起動
```