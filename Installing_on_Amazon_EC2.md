# Amazon EC2へのインストール

動作にはSmallインスタンス以上を強く推奨します。

ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。また、以下の操作はAmazon Linux AMIを使用した場合のものです。

作成したサーバにログインします。

```bash
$ ssh ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -l ec2-user -i ~/.ssh/ec2key.pem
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
$ gem2.3 install rails -v=4.2.7.1
$ rails new enju_ec2 -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
$ cd enju_ec2
$ bundle install --path vendor/bundle
```

データベースの接続設定を編集します。

```
$ perl -p -i -e 's/username: enju_ec2/username: ec2-user/g' config/database.yml
```

初期設定を行います。インストールスクリプトを実行します。

```bash
$ bundle exec rake db:create:all
$ bundle exec rails g enju_leaf:setup
$ RAILS_ENV=production rails g enju_leaf:quick_install
$ bundle exec rake assets:precompile
```

環境変数を保存するファイルを作成します。

```
$ echo RAILS_ENV=production >> .env
$ echo SECRET_KEY_BASE=`bundle exec rake secret` >> .env
$ echo RAILS_SERVE_STATIC_FILES=true >> .env
```

非同期処理用サーバ、検索サーバ、Webサーバを起動します。


```bash
$ RAILS_ENV=production foreman start
```

Amazon EC2のコンソールを開き、Security Groupの設定でTCP3000番ポートへの通信を許可するように変更してください。変更が確認できたら、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:3000 をWebブラウザで開きます。