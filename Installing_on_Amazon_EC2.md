## ご注意


**Next-L Enju Leaf 1.4以降のWindows環境でのインストール方法は、[[Docker]]を参照してください。以下の情報は、2022年4月時点ではメンテナンスしていません。**


***


## Amazon EC2へのインストール

動作にはSmallインスタンス以上を強く推奨します。

ここでは、作成したサーバ（インスタンス）のパブリックIPを WWW.XXX.YYY.ZZZ 、作成したsshキーをec2key.pemとします。また、以下の操作はAmazon Linux AMIを使用した場合のものです。

作成したサーバにログインします。

```bash
$ ssh -i "ec2key.pem" ec2-user@WWW.XXX.YYY.ZZZ
#"ec2key.pem"の部分はキーへのパスです。
#例えばユーザフォルダの内の.sshフォルダにキーがある場合、ssh -i "~/.ssh/ec2key.pem" ec2-user@WWW.XXX.YYY.ZZZ となります。
#キーへのアクセス許可はコマンドの chmod 400 ec2key.pem などで行います。
```

必要なパッケージをインストールします。

```bash
$ sudo yum install ruby23-devel
$ sudo yum install ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel libicu-devel
$ sudo yum --enablerepo=epel install redis nodejs
```

データベースをインストールします。ここではPostgreSQLを選択しています。

```bash
$ sudo yum install postgresql95-devel postgresql95-server
$ sudo service postgresql95 initdb
```

PostgreSQLとmemcachedを起動し、自動起動を設定します。

```bash
$ sudo /etc/init.d/postgresql95 start
$ sudo /etc/init.d/memcached start
$ sudo /etc/init.d/redis start
$ sudo chkconfig postgresql95 on
$ sudo chkconfig memcached on
$ sudo chkconfig redis on
```

PostgreSQLのユーザを作成します。

```bash
$ sudo su postgres -l -c 'createuser -d ec2-user'
```

PostgreSQLのセキュリティ設定を変更します。

```
$ sudo vi /var/lib/pgsql95/data/pg_hba.conf
```

```
host    all             ec2-user        127.0.0.1/32            trust # この行を追加
host    all             all             127.0.0.1/32            ident
```

アプリケーションを作成し、依存ライブラリをインストールします。ここではPostgreSQLを使用する例を示しています。

```bash
$ gem2.3 install rails -v=4.2.10
$ gem2.3 install foreman
$ rails new enju_ec2 -m https://gist.github.com/nabeta/8024918f41242a16719796c962ed2af1.txt -d postgresql --skip-bundle
$ cd enju_ec2
$ bundle install --path vendor/bundle
```

データベースの接続設定を編集します。

```
$ perl -p -i -e 's/username: enju_ec2/username: ec2-user/g' config/database.yml
```

データベースを作成します。

```bash
$ bundle exec rake db:create:all
```


あとは[通常のインストール手順](https://github.com/next-l/enju_leaf/wiki/Install#enju-leaf%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)に従ってください。

なお、Webブラウザでのアクセスの際には、事前にAmazon EC2のコンソールを開き、Security Groupの設定でTCP3000番ポートへの通信を許可するように変更してください。変更が確認できたら、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:3000 をWebブラウザで開いてください。