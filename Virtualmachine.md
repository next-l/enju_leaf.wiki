# 仮想マシン

Next-L Enju Leafインストール済みの仮想マシン(Ubuntu Server 12.04 32bit/64bit)を配布しています。

## 用意するもの

* [仮想マシンのイメージ](http://www.next-l.jp/?page=VM) （最新のものをダウンロードしてください）
* [VMware Player](https://my.vmware.com/jp/web/vmware/info/slug/desktop_end_user_computing/vmware_fusion/6_0) （Windows/Linux、無償）
* [VMware Fusion](https://my.vmware.com/jp/web/vmware/info/slug/desktop_end_user_computing/vmware_fusion/6_0) （MacOSX、有償）

## 使用方法

* ダウンロードしたファイルを展開し、enju_leaf_（バージョン名）.vmwarevm を開いて仮想マシンを起動します。
* 仮想マシンが起動したら、VMware仮想マシンのコンソールにログインします。ユーザ名はenju, パスワードはenjupasswordです。
* 以下のコマンドを実行してIPアドレスを確認します。

```bash
$ /sbin/ifconfig
```

* 上記で確認したIPアドレスを、Webブラウザーのアドレス欄に入力してください。初回のアクセスには時間がかかります。
* Enjuの管理者のユーザ名はadmin、初期パスワードはadminpasswordです。コンソールにログインするときのものと異なるので注意してください。

## Next-L Enjuの更新

以下の手順で行ってください。

```bash
$ cd enju_leaf_1
$ bundle update
$ rake db:migrate RAILS_ENV=production
$ sudo reboot
```
