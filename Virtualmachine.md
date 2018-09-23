# 仮想マシン

Next-L Enju Leafインストール済みの仮想マシン(Ubuntu Server 16.04 64bit)を配布しています。 qemuイメージに変換して使えます。

## 用意するもの

[[Vagrant]]と[[qemu-kvm]]をごらんください。

## 使用方法

* 仮想マシンのユーザ名はvagrant, パスワードはvagrantです。
* Enjuの管理者のユーザ名はenjuadmin、初期パスワードはadminpasswordです。仮想マシンにログインするときのものと異なるので注意してください。

## Next-L Enjuの更新

以下の手順で行ってください。

```bash
$ vagrant ssh
```

```bash
$ cd enju
$ bundle update
$ sudo reboot
```
