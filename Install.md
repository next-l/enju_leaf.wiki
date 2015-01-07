# インストール / How to install Next-L Enju Leaf

* お急ぎの方は、[[VirtualMachine]]をお試しください。
* Windowsでのインストールは、[[Installing_on_Windows]]を参照してください。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby > 1.9.3 （2.1系以上を推奨。1.8系では動作しません）
* Ruby on Rails 4.1系（推奨、4.1.9以上）/ 3.2系（3.2.21以上）
 * 4.2系での動作は検証中です
* Java SE 7
* PostgreSQL > 9.0 (推奨 / recommended) / MySQL > 5.5 / SQLite > 3.3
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
$ sudo rpm -ivh http://download-i2.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
$ sudo yum install ruby-devel java-1.7.0-openjdk-headless ImageMagick \
 memcached nodejs git gcc-c++ libxslt-devel libicu-devel zlib-devel \
 redis make tar patch
$ sudo systemctl start memcached.service
$ sudo systemctl start redis.service
```

PostgreSQLを使用する場合:

```bash
$ sudo yum install postgresql-server postgresql-devel
$ sudo postgresql-setup initdb
$ sudo systemctl start postgresql
```

MySQLを使用する場合:

```bash
$ sudo yum install mysql-server mariadb-devel
$ sudo systemctl start mariadb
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
# 以下はOSX 10.10, Xcode 6.0.1での例です
$ brew install rbenv ruby-build memcached imagemagick node redis
$ brew install openssl readline icu4c
$ rbenv install 2.1.5
$ rbenv global 2.1.5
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
ruby 2.1.3p242 (2014-09-19 revision 47630) [x86_64-darwin14.0]
```

Ruby 1.9.3以上がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Enju Leaf本体のインストール

railsをインストールします。

```bash
$ gem install rails -v 4.1.9
```

新しいRailsアプリケーションを作成します。その際、テンプレートのURLとデータベースの種類を指定します。
以下の例ではSQLiteを使用しています。

```bash
# "your_enju"の部分は変更できます。変更した場合、以降の操作では該当部分を変更したものに読み替えてください。
# SQLiteを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d sqlite3 --skip-bundle
# PostgreSQLを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
# MySQLを使用する場合。
$ rails new your_enju -m https://gist.github.com/5357321.txt -d mysql --skip-bundle

# 開発中のmasterブランチを使用する場合、アプリケーションテンプレートファイルが異なります。
# "sqlite3"の部分を使用するDBに応じて変更してください。
$ rails new your_enju -m https://gist.github.com/6319160.txt -d sqlite3 --skip-bundle
```

作成したアプリケーションのディレクトリに移動し、必要なライブラリをインストールします。

```bash
$ cd your_enju
$ bundle -j4 # 必要に応じて --path vendor/bundle を追加
# homebrewのバージョンが0.9以降でnokogiriのインストールがエラーになる場合、http://nokogiri.org/tutorials/installing_nokogiri.html を参照し、手動でlibiconvをインストールしておく必要がある。wgetが使えない場合は、curl -Oに置き換えて行う。
$ bundle install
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

rails4.1系をお使いの方は、

```bash
$ rake secret
```

と入力し、その出力結果を config/secrets.yml に記入してください。

変更前:
```yaml
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```

変更後:
```yaml
# このキーをコピーしてはいけません
# 必ずご自分の環境で rake secret の出力結果をコピーしてください
production:
  secret_key_base: 9dc795829a18d8e18a72d64ca7e2a6107d557a0e55cbfcd103fa4a835745f9b920d7e39e7035549d937265d13e5688909c8c11074e4d9811d97f24380a5f9696
```

インストール作業はこれで完了です。

## アプリケーションの起動

非同期処理用サーバを起動します。

```bash
$ rake environment resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production TERM_CHILD=1
```

検索サーバとWebサーバを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
$ rails s -p 3000 -e production
```

Webブラウザで [http://localhost:3000](http://localhost:3000) を開きます。初期アカウントは "enjuadmin", パスワードは "adminpassword" です。
- 【注意】なお、Rails3.2系で新規インストールした場合の初期アカウント名は "admin" です（パスワードは"adminpassword"）。

Go to [http://localhost:3000](http://localhost:3000) with your web browser. The default account is "enjuadmin" with the password "adminpassword".
- Note that the default account name is "admin" if you are installing enju_leaf with Rails 3.2.x (Password is "adminpassword").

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
resque: bundle exec rake environment resque:work QUEUE=* TERM_CHILD=1
web: bundle exec rails s
```

以後は以下の手順で、Webサーバや検索サーバが一度に起動できるようになります。停止はCtrl+Cキーで行います。

```bash
$ RAILS_ENV=production foreman start
```