# 仮想マシン

※詳細な手順書は http://enju.github.com/manual/enju_install_vm.html をご覧ください。

Enju Leafインストール済みの仮想マシン(Ubuntu Server 11.10 32bit/64bit)を配布しています。

## 用意するもの

* [仮想マシンのイメージ](http://www.next-l.jp/download/vm/) （最新のものをダウンロードしてください）
* [VMware Player](http://downloads.vmware.com/jp/d/info/desktop_end_user_computing/vmware_player/4_0) （Windows/Linux、無償）
* [VMware Fusion](http://downloads.vmware.com/d/info/desktop_end_user_computing/vmware_fusion/4_0) （MacOSX、有償）

## 使用方法

* ダウンロードしたファイルを展開し、enju_ubuntu.vmwarevm を開いて仮想マシンを起動します。
* 仮想マシンが起動したら、VMware仮想マシンのコンソールにログインします。ユーザ名はenju, パスワードはenjupasswordです。
* 以下のコマンドを実行してEnjuを起動します。

<pre>
$ sudo enju start
</pre>

* 以下のコマンドを実行してIPアドレスを確認します。

<pre>
$ /sbin/ifconfig
</pre>

* 上記で確認したIPアドレスを、Webブラウザーのアドレス欄に入力してください。初回のアクセスには時間がかかります。
* Enjuの管理者のユーザ名はadmin、初期パスワードはadminpasswordです。コンソールにログインするときのものと異なるので注意してください。

## Enjuの更新

以下の手順で行ってください。

<pre>
$ cd enju_leaf
$ git pull origin 1.0
$ gem update
$ bundle update
$ rake db:migrate RAILS_ENV=production
$ sudo /etc/init.d/apache2 restart
</pre>