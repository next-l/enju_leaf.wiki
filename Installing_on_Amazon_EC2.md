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
$ sudo /etc/init.d/redis start
$ sudo chkconfig postgresql on
$ sudo chkconfig memcached on
$ sudo chkconfig redis on
```

PostgreSQLのユーザを作成します。

```bash
$ sudo su postgres -l -c 'createuser -d ec2-user'
```

アプリケーションを作成します。ここではPostgreSQLを使用する例を示しています。

```bash
$ rails new enju_ec2 -d postgresql --skip-bundle
```

Gemfileを編集します。

```bash
$ cd enju_ec2
$ vi Gemfile
```

```ruby
# 以下の行を追加
gem 'enju_leaf', :git => 'git://github.com/nabeta/enju_leaf.git', :branch => 'gem'
gem 'enju_flower', '~> 0.1.0.pre3'
gem 'enju_ndl', '~> 0.1.0.pre13'
gem 'enju_circulation', '~> 0.1.0.pre18'
gem 'enju_subject', '~> 0.1.0.pre10'
gem 'charlock_holmes'
gem 'sunspot_solr'

  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
```

Gemfileを保存し、依存ライブラリをインストールします。

```bash
$ gem1.9 install bundler
$ gem1.9 install charlock_holmes -- --with-icu-dir=/usr
$ bundle update
```

初期設定を行います。インストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ rake db:create:all
$ rake db:migrate RAILS_ENV=production
$ RAILS_ENV=production rails g enju_leaf:quick_install
```

Solrを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
```

初期設定ファイル、CSSとJavaScriptのキャッシュの作成を行います。

```bash
$ rake db:seed RAILS_ENV=production
$ rake assets:precompile
```

非同期処理用サーバとWebサーバを起動します。

```bash
$ rake resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production
$ rails s -e production
```

Amazon EC2のコンソールを開き、Security Groupの設定でTCP3000番ポートへの通信を許可するように変更してください。変更が確認できたら、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:3000 をWebブラウザで開きます。