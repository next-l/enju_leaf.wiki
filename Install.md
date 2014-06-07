# インストール / How to install Next-L Enju Leaf

* お急ぎの方は、[[VirtualMachine]]をお試しください。
* Windowsでのインストールは、[[Installing_on_Windows]]を参照してください。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby > 1.9.3 （2.0系以上を推奨。1.8系では動作しません）
* Ruby on Rails > 3.2.18 （4.1系対応版はmasterブランチで開発中です）
* Java SE 7
* PostgreSQL > 8.4 (推奨 / recommended) / MySQL > 5.0 / SQLite > 3.3
* [memcached](http://memcached.org/)
* [ImageMagick](http://www.imagemagick.org/script/index.php)
* [Redis](http://redis.io/)

### クライアント側

* Internet Explorer 9 以上
* 2011年以降にリリースされた Mozilla Firefox / Safari / Opera / Google Chrome

## セットアップ / Setup

### Debian / Ubuntu

Ubuntuは12.04以降を推奨します。Debian Wheezyを使用する場合、/etc/apt/sources.list に以下の行を追加してください。

```
deb http://ftp.jp.debian.org/debian wheezy-backports main
```

必要なソフトウェアをインストールします。

```bash
$ sudo apt-get install ruby1.9.1-dev # Ubuntu 13.10以降は"ruby2.0-dev"
$ sudo apt-get install memcached imagemagick libicu-dev \
 openjdk-7-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install libsqlite3-dev #SQLite3を使用する場合
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
```

### CentOS

```bash
$ wget http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
$ sudo rpm -ivh epel-release-6-8.noarch.rpm
$ sudo yum install centos-release-SCL
$ sudo yum install ruby193 ruby193-ruby-devel 
$ sudo yum install java-1.7.0-openjdk ImageMagick memcached nodejs \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ scl enable ruby193 postgresql92 bash
$ sudo chkconfig memcached on
$ sudo service memcached start
$ sudo chkconfig redis on
$ sudo service redis start
$ gem install bundler
```

PostgreSQLを使用する場合:

```bash
$ sudo yum install postgresql92 postgresql92-postgresql-devel
$ scl enable ruby193 postgresql92 nodejs010 bash
$ sudo service postgresql92-postgresql initdb
$ sudo chkconfig postgresql92-postgresql on
$ sudo /etc/init.d/postgresql92-postgresql start
```

MySQLを使用する場合:

```bash
$ sudo yum install mysql-server mysql-devel
$ sudo chkconfig mysqld on
$ sudo service mysqld start
```

SQLiteを使用する場合:

```bash
$ sudo yum install sqlite-devel
```

### Fedora

```bash
$ sudo yum install ruby git patch memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel gcc-c++ libxslt-devel redis nodejs libicu-devel
```

PostgreSQLを使用する場合:

```bash
$ sudo yum install postgresql-server postgresql-devel
$ sudo service postgresql initdb
$ sudo chkconfig postgresql on
$ sudo service postgresql start
```

MySQLを使用する場合:

```bash
$ sudo yum install mysql-server mysql-devel
$ sudo chkconfig mysqld on
$ sudo service mysqld start
```

SQLiteを使用する場合:

```bash
$ sudo yum install sqlite-devel
```

### MacOSX

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](http://mxcl.github.com/homebrew/) をインストールした後、以下のコマンドを実行します。

```bash
$ brew install readline openssl rbenv ruby-build
$ brew link readline openssl
$ rbenv install 2.1.1
$ rbenv global 2.1.1
$ brew install memcached imagemagick node redis
```

PostgreSQLを使用する場合:

```bash
$ brew install postgresql
$ initdb /usr/local/var/postgres
```

MySQLを使用する場合:

```bash
$ brew install mysql
$ unset TMPDIR
$ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
```

パスの設定の変更を反映させます。

```bash
$ source ~/.profile
```

memcached, redis-server, PosergreSQL（もしくはMySQL）を起動します。

```bash
$ memcached &
$ redis-server &
$ postgres -D /usr/local/var/postgres & # PostgreSQLの場合
$ mysql.server start # MySQLの場合
```

***

Rubyがインストールされているかどうかを確認します。以下のように「ruby」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 2.0.0p353 (2013-11-22 revision 43784) [x86_64-darwin13.0.0]
```

Ruby 1.9.3以上がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Enju Leaf本体のインストール

railsをインストールします。

```bash
$ gem install rails --version=3.2.18
```

新しいRailsアプリケーションを作成します。その際、テンプレートのURLとデータベースの種類を指定します。
以下の例ではSQLiteを使用しています。

```bash
# 以下はSQLiteを使用する場合。PostgreSQLを使用する場合は末尾の"sqlite3"を"postgresql"に、
# MySQLを使用する場合は"mysql"に変更すること
$ rails _3.2.18_ new your_enju -m https://gist.github.com/5357321.txt -d sqlite3 --skip-bundle

# 開発中のmasterブランチを使用する場合、アプリケーションテンプレートファイルが異なります
$ rails _4.1.1_ new your_enju -m https://gist.github.com/6319160.txt -d sqlite3 --skip-bundle
```

作成したアプリケーションのディレクトリに移動し、必要なライブラリをインストールします。

```bash
$ cd your_enju
$ bundle -j4 # 必要に応じて --path vendor/bundle を追加
```

***

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ログイン中のユーザ名をyourdbuserとしています。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c createuser yourdbuser # -p yourpassword 
```

必要に応じて、データベースの接続情報を編集します。

```bash
$ vi config/database.yml
```

データベースを作成します。

```bash
$ rake db:create:all
```

### MySQL

MySQLの設定ファイル(/etc/my.cnf、あるいは/etc/mysql/my.cnf等。OSや環境によって異なります)を開き、
Add the following lines in your MySQL configuration file (/etc/my.cnf) if not present.

```bash
$ vi /etc/my.cnf # OSや環境によって場所は異なります
```

以下の行がなければ追加します。

```
[mysql]
default-character-set=utf8

[mysqld]
default-character-set=utf8
character_set_server=utf8
skip-character-set-client-handshake
default-storage-engine = innodb
```

必要に応じて、データベースの接続情報を編集します。

```bash
$ vi config/database.yml
```

データベースを作成します。

```bash
$ rake db:create:all
```

### SQLite

特に設定することはありません。

***

enju_leafのインストールスクリプトを実行します。

```bash
$ rails g enju_leaf:setup
$ ENJU_ENV=production rails g enju_leaf:quick_install
```

以下のような出力があれば、インストールスクリプトの実行は成功しています。

```
Successfully stopped Solr ...
```

定時に実行される処理(cronタスク)を登録します。この作業は、ローカル環境でテストする場合は必要ありません。

```bash
$ whenever --update-crontab
```

インストール作業はこれで完了です。

## アプリケーションの起動

非同期処理用サーバを起動します。

```bash
$ rake environment resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production
```

検索サーバとWebサーバを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails s -p 3000 -e production
```

Webブラウザで [http://localhost:3000](http://localhost:3000) を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

Go to [http://localhost:3000](http://localhost:3000) with your web browser. The default account is "admin" with the password "adminpassword".

WebサーバはCtrl + Cで停止します。検索サーバは以下のようにして停止します。

```bash
$ rake sunspot:solr:stop RAILS_ENV=production
```

再度起動する場合は、検索サーバ→Webサーバの順に起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails s -p 3000 -e production
```

### 便利な起動手順

サーバの起動には、foremanを使用すると便利です。

以下のような内容のファイルを"Procfile"という名前で作成し、your_enjuディレクトリに保存します。

```text
memcached: memcached # すでにmemcachedが自動起動している場合は不要
redis: redis-server # すでにredis-serverが自動起動している場合は不要
solr: bundle exec rake sunspot:solr:run
resque: bundle exec rake environment resque:work QUEUE=*
web: bundle exec rails s
```

以後は以下の手順で、Webサーバや検索サーバが一度に起動できるようになります。停止はCtrl+Cキーで行います。

```bash
$ RAILS_ENV=production foreman start
```