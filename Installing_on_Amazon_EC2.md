# Amazon EC2へのインストール

動作にはSmallインスタンス以上を強く推奨します。

ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。また、以下の操作はAmazon Linux AMIを使用した場合のものです。

作成したサーバにログインします。

```bash
$ ssh ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -l ec2-user -i ~/.ssh/ec2key.pem
```

必要なパッケージをインストールします。

```bash
$ sudo yum install ruby19-devel ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
```

データベースをインストールします。ここではPostgreSQLを選択しています。

```bash
$ sudo yum install postgresql9-devel postgresql9-server
$ sudo service postgresql initdb
```

PostgreSQLとmemcachedを起動し、自動起動を設定します。

```bash
$ sudo /etc/init.d/postgresql start
$ sudo /etc/init.d/memcached start
$ sudo chkconfig postgresql on
$ sudo chkconfig memcached on
```

PostgreSQLのユーザを作成します。

```bash
$ sudo su postgres -l -c 'createuser -d ec2-user'
```

enju_leafのソースコードを取得します。

```bash
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
```

データベースの設定ファイルを編集します。ここではPostgreSQLを使用する例を示しています。

```bash
$ cp config/database.yml-pgsql.sample config/database.yml
$ vi config/database.yml
```

Gemfileを編集します。

```bash
$ vi Gemfile
```

118行目を編集します。

```ruby
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
```

Gemfileを保存し、依存ライブラリをインストールします。

```bash
$ gem1.9 install bundler
$ gem1.9 install charlock_holmes -- --with-icu-dir=/usr
$ bundle update
```

初期設定を行います。

```bash
$ cp config/application.rb.sample config/application.rb
$ rake enju:setup RAILS_ENV=production
$ rake assets:precompile
```

Solrを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
```

初期データを登録します。

```bash
$ rake db:seed RAILS_ENV=production
```

Webサーバを起動します。

```bash
$ rails s -e production
```

Amazon EC2のコンソールを開き、Security Groupの設定でTCP3000番ポートへの通信を許可するように変更してください。変更が確認できたら、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:3000 をWebブラウザで開きます。