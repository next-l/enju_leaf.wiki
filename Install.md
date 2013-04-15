# インストール / How to install Next-L Enju Leaf

* <s>お急ぎの方は、[[VirtualMachine]]をお試しください。</s> バージョン1.0.5以降の仮想マシンはまだ作成していません。
* Windowsでのインストールは、[[Installing_on_Windows]]を参照してください。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby 1.9.3, 2.0.0 （1.8系では動作しません）
* Ruby on Rails 3.2 （最新版を推奨）
* Java SE 7
* PostgreSQL > 8.4 (推奨 / recommended) / MySQL > 5.0 / SQLite > 3.3
* [memcached](http://memcached.org/)
* [ImageMagick](http://www.imagemagick.org/script/index.php)
* [Redis](http://redis.io/)

### クライアント側

* Internet Explorer 8 以上
* 2011年以降にリリースされた Mozilla Firefox / Safari / Opera / Google Chrome

## セットアップ / Setup

### Debian / Ubuntu

Ubuntuは12.04以降を推奨します。

```bash
$ sudo apt-get install ruby1.9.1-dev
$ sudo apt-get install memcached imagemagick libicu-dev \
 openjdk-7-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
```

### CentOS / Scientific Linux

```bash
$ wget http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-7.noarch.rpm
$ sudo rpm -ivh epel-release-6-7.noarch.rpm
$ sudo yum install java-1.7.0-openjdk ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ sudo chkconfig memcached on
$ sudo service memcached start
$ sudo chkconfig redis on
$ sudo service redis start
```

PostgreSQLを使用する場合:

```bash
$ wget http://yum.postgresql.org/9.2/redhat/rhel-6-x86_64/pgdg-centos92-9.2-6.noarch.rpm
$ sudo rpm -ivh pgdg-centos92-9.2-6.noarch.rpm
$ sudo yum install postgresql92-server postgresql92-devel
$ sudo service postgresql-9.2 initdb
$ sudo chkconfig postgresql-9.2 on
$ sudo service postgresql-9.2 start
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
$ sudo yum install ruby git memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel gcc-c++ libxslt-devel redis nodejs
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
$ brew install readline openssl
$ brew link readline openssl
$ CONFIGURE_OPTS="--with-readline-dir=/usr/local --with-openssl-dir=/usr/local" rbenv install 1.9.3-p392
$ brew install memcached imagemagick node redis
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.memcached.plist
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

PostgreSQLを使用する場合:

```bash
$ brew install postgresql
$ initdb /usr/local/var/postgres
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/postgresql/9.2.1/homebrew.mxcl.postgresql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```

MySQLを使用する場合:

```bash
$ brew install mysql
$ unset TMPDIR
$ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/mysql/5.5.28/homebrew.mxcl.mysql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
```

~/.profile か ~/.bash_profile を開き、

```bash
$ vi ~/.profile
```

以下の行を追加します。

```bash
# 編集後
export PATH=/usr/local/bin:$PATH
```

変更を反映させます。

```bash
$ source ~/.profile
```

***

Ruby 1.9.3がインストールされているかどうかを確認します。以下のように「ruby 1.9.3」という文字が含まれている実行結果が返ってくれば、正しくインストールされています。

```bash
$ ruby -v
ruby 1.9.3p392 (2013-02-22 revision 39386) [x86_64-darwin12.2.0]
```

Ruby 1.9.3がインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。

## Enju Leaf本体のインストール

railsをインストールし、新しいRailsアプリケーションを作成します。

```bash
$ gem install bundler rails
# 以下はPostgreSQLを使用する場合。MySQLを使用する場合は"postgresql"を"mysql"に、
# SQLiteを使用する場合は"sqlite3"に変更すること
$ rails new your_enju --skip-bundle -d postgresql
$ cd your_enju
```

Gemfileを編集します。

```bash
$ vi Gemfile
```

以下の行を追加します。

```ruby
gem 'enju_leaf', '~> 1.1.0.beta3'
gem 'enju_flower', '~> 0.1.0.pre3'
gem 'enju_ndl', '~> 0.1.0.pre13'
gem 'enju_circulation', '~> 0.1.0.pre19'
gem 'enju_subject', '~> 0.1.0.pre11'
gem 'sunspot_solr'

gem 'exception_notification'
gem 'whenever', :require => false
gem 'resque-scheduler', :require => 'resque_scheduler'
```

言語の判別にcharlock_holmesを使用する場合（多言語を扱う場合に推奨します）、以下の行を追加します。

```ruby
gem 'charlock_holmes' # この行を追加
```

node.jsをインストールしていない場合（上記の例ではCentOS）、Gemfileの以下の行を編集し、therubyracerを有効にします。

```ruby
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
```

charlock_holmesを使用する場合、ライブラリを手動でインストールします。

```bash
$ gem install charlock_holmes -- --with-icu-dir=/usr
```

その他の依存ライブラリをインストールし、初期設定用のファイルをコピーします。

```bash
$ bundle
$ rails g enju_leaf:setup
```

なお、以上の手順を簡略化するためのテンプレートを用意しています。charlock_holmesやtherubyracerを使用する必要がある場合は、手動でGemfileを修正してください。

```bash
# 以下はPostgreSQLを使用する場合。MySQLを使用する場合は"postgresql"を"mysql"に、
# SQLiteを使用する場合は"sqlite3"に変更すること
$ rails new your_enju -m https://gist.github.com/5357321.txt -d postgresql
$ cd your_enju
$ vi Gemfile # Gemfileを編集する場合
$ bundle update # Gemfileを編集した場合
```

(以下、特に断りのない限り、your_enju/以下での作業となります。)

***

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ログイン中のユーザ名をyourdbuserとしています。

```bash
# 必要に応じて -p オプションでパスワードを設定すること
$ sudo su postgres -c createuser yourdbuser # -p yourpassword 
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

データベースを作成します。

```bash
$ rake db:create:all
```

### SQLite

特に設定することはありません。

***

## Enju Leaf本体のインストール(続)

インストールスクリプトを実行します。

```bash
$ rake db:migrate RAILS_ENV=production
$ RAILS_ENV=production rails g enju_leaf:quick_install
```

検索サーバを起動します。

```bash
$ rake sunspot:solr:start RAILS_ENV=production
```

初期設定ファイルの登録を行います。

```bash
$ rake db:seed RAILS_ENV=production
```

以下の出力があれば登録に成功しています。

```
Administrator account created.
```

定時に実行される処理(cronタスク)を登録します。

```bash
$ whenever --update-crontab
```

インストール作業はこれで完了です。

## アプリケーションの起動

非同期処理用サーバとWebサーバを起動します。

```bash
$ rake environment resque:work QUEUE=* BACKGROUND=yes RAILS_ENV=production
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