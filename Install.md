# インストール / How to install Next-L Enju Leaf

* <s>お急ぎの方は、[[VirtualMachine]]をお試しください。</s> バージョン1.0.5以降の仮想マシンはまだ作成していません。
* Amazon EC2でのインストールは、[[Installing_on_Amazon_EC2]]を参照してください。
* Herokuでのインストールは、[[Installing_on_Heroku]]を参照してください。

## 必要なもの / Requirement

### サーバ側

* Ruby
 * Ruby > 1.9.3 （1.8系では動作しません）
* Ruby on Rails 3.2 （最新版を推奨）
* Java SE 6 / 7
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

<pre>
$ sudo apt-get install ruby1.9.1-dev
$ sudo apt-get install memcached imagemagick libicu-dev \
 openjdk-6-jre-headless git libxslt1-dev build-essential nodejs redis-server
$ sudo apt-get install postgresql libpq-dev # PostgreSQLを使用する場合
$ sudo apt-get install mysql-server libmysqlclient-dev # MySQLを使用する場合
</pre>

### CentOS / Scientific Linux

<pre>
$ wget http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-7.noarch.rpm
$ sudo rpm -ivh epel-release-6-7.noarch.rpm
$ wget http://yum.postgresql.org/9.2/redhat/rhel-6-x86_64/pgdg-centos92-9.2-6.noarch.rpm
$ sudo rpm -ivh pgdg-centos92-9.2-6.noarch.rpm
$ sudo yum install java-1.6.0-openjdk ImageMagick memcached \
 git gcc-c++ libxslt-devel curl-devel openssl-devel libyaml-devel \
 readline-devel libffi-devel make zlib-devel redis libicu-devel
$ sudo yum install postgresql91-server postgresql91-devel # PostgreSQLを使用する場合
$ sudo service postgresql-9.2 initdb # PostgreSQLを使用する場合
$ sudo chkconfig postgresql-9.2 on # PostgreSQLを使用する場合
$ sudo service postgresql-9.2 start # PostgreSQLを使用する場合
$ sudo yum install mysql-server mysql-devel # MySQLを使用する場合
$ sudo chkconfig mysqld on # MySQLを使用する場合
$ sudo service mysqld start # MySQLを使用する場合
$ sudo chkconfig memcached on
$ sudo service memcached start
</pre>

### Fedora

<pre>
$ sudo install ruby git postgresql-server memcached ImageMagick java-1.7.0-openjdk \
 curl-devel openssl-devel ruby-devel postgresql-devel gcc-c++ libxslt-devel redis
</pre>

### MacOSX

[Xcode](http://developer.apple.com/xcode/) と [Homebrew](http://mxcl.github.com/homebrew/) をインストールした後、以下のコマンドを実行します。

<pre>
$ brew install readline openssl
$ brew link readline openssl
$ CONFIGURE_OPTS="--with-readline-dir=/usr/local --with-openssl-dir=/usr/local" rbenv install 1.9.3-p327
$ brew install memcached imagemagick node redis
</pre>

PostgreSQLを使用する場合:

<pre>
$ brew install postgresql
$ initdb /usr/local/var/postgres
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/postgresql/9.2.1/homebrew.mxcl.postgresql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
</pre>

MySQLを使用する場合:

<pre>
$ brew install mysql
$ unset TMPDIR
$ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
$ mkdir -p ~/Library/LaunchAgents
$ cp /usr/local/Cellar/mysql/5.5.20/homebrew.mxcl.mysql.plist ~/Library/LaunchAgents/
$ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
</pre>

~/.profile か ~/.bash_profile を開き、

<pre>
$ vi ~/.profile
</pre>

以下の行を追加します。

<pre>
# 編集後
export PATH=/usr/local/bin:$PATH
</pre>

***

Rubyがインストールされているかどうかを確認します。

<pre>
$ which ruby
</pre>

以下のように実行結果が返ってきたら、Rubyがインストールされています。

<pre>
/usr/bin/ruby # homebrewでインストールした場合は /usr/local/bin/ruby
</pre>

Rubyがインストールされておらず、またお使いのOSのパッケージに存在しない場合、 [rbenv](https://github.com/sstephenson/rbenv) と [ruby-build](https://github.com/sstephenson/ruby-build) を使用してインストールしてください。バージョンは1.9.3を強く推奨します。

## Enju Leaf本体のインストール

Next-L Enjuのソースコードを取得します。

<pre>
$ gem install bundler
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
</pre>

(以下、特に断りのない限り、enju_leaf/以下での作業となります。)

初期設定ファイルをコピーします。

<pre>
$ cp config/application.rb.sample config/application.rb
$ cp config/database.yml-pgsql config/database.yml # PostgreSQLを使用する場合
$ cp config/database.yml-mysql config/database.yml # MySQLを使用する場合
$ cp config/database.yml-sqlite config/database.yml # SQLiteを使用する場合
</pre>

***

データベースの設定を行います。

### PostgreSQL

PostgreSQLのユーザを追加します。以下の例では、ユーザ名をyourdbuser, パスワードをyourdbpasswordとしています。

<pre>
$ sudo su postgres -c createuser yourdbuser -P yourdbpassword
</pre>

config/database.yml の10, 11, 37, 38, 43, 44行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 10, 11, 37 ,38, 43, 44.

<pre>
    production:
      adapter: postgresql
      database: enju_production
      username: yourdbuser
      password: yourdbpassword
</pre>

### MySQL

Gemfile を編集します。
Edit Gemfile.

<pre>
$ vi ./Gemfile
</pre>

gem 'pg'の行をコメントアウトして、gem 'mysql2'を追記してください。

<pre>
  #gem 'pg'
  gem 'mysql2'
</pre>

MySQLの設定ファイル(/etc/my.cnf、あるいは/etc/mysql/my.cnf等。OSや環境によって異なります)を開き、
Add the following lines in your MySQL configuration file (/etc/my.cnf) if not present.

<pre>
$ vi /etc/my.cnf ※OSや環境によって場所は異なります
</pre>

以下の行がなければ追加します。

<pre>
[mysql]
default-character-set=utf8

[mysqld]
default-character-set=utf8
character_set_server=utf8
skip-character-set-client-handshake
default-storage-engine = innodb
</pre>

config/database.yml の17-20, 30-32, 37-39行目を編集します。コロン(:)の前には必ずスペースを入れてください。
Edit config/database.yml at the line 17-20, line 30-32, line 37-39.

<pre>
    production:
      adapter: mysql2
      database: enju_production
      username: yourdbuser
      password: yourdbpassworrd
      socket: /var/run/mysqld/mysqld.sock
</pre>

MySQLのソケットの場所を確認するには、以下のコマンドを実行します。
To check the path to MySQL socket, run the following command.

<pre>
$ mysqladmin variables -u root -p yourdbpassword | grep socket
</pre>

### SQLite

Gemファイルを編集します。
Edit Gemfile.

<pre>
$ vi ./Gemfile
</pre>

以下のように変更します。

<pre>
  #gem 'pg'
  gem 'sqlite3'
</pre>

***

## Enju Leaf本体のインストール(続)

node.jsをインストールしていない場合（上記の例ではCentOS）、Gemfileの118行目を編集します。

<pre>
  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  gem 'therubyracer', :platform => :ruby # 行頭の"#"を削除
</pre>

必要なライブラリをインストールします。

<pre>
$ bundle
</pre>

データベース、初期設定ファイル、CSSとJavaScriptのキャッシュの作成を行います。

<pre>
$ cp config/application.rb.sample config/application.rb
$ rake enju:setup RAILS_ENV=production
$ rake assets:precompile
</pre>

定時に実行される処理(cronタスク)の設定ファイルを編集します。

<pre>
$ vi config/schedule.rb
</pre>

<pre>
# line 22. change the path
# enju_leafを展開したディレクトリを指定する。 eg. set :path, '/home/nabeta/enju_leaf'
set :path, '/path/to/enju_leaf'
</pre>

処理を登録します。

<pre>
$ whenever --update-crontab
</pre>

検索サーバを起動します。

<pre>
$ rake sunspot:solr:start RAILS_ENV=production
</pre>

初期データを登録します。

<pre>
$ rake db:seed RAILS_ENV=production
</pre>

Webサーバと非同期処理用サーバを起動します。

<pre>
$ rake resque:work RAILS_ENV=production QUEUE=* BACKGROUND=yes
$ rails server -e production -p 3000
</pre>

Webブラウザで http://localhost:3000/ を開きます。初期アカウントは "admin", パスワードは "adminpassword" です。

Go to http://localhost:3000/ with your web browser. The default account is "admin" with the password "adminpassword".

WebサーバはCtrl + Cで停止します。検索サーバは以下のようにして停止します。

<pre>
 $ rake sunspot:solr:stop RAILS_ENV=production
</pre>

再度起動する場合は、検索サーバ→Webサーバの順に起動します。

<pre>
 $ rake sunspot:solr:start RAILS_ENV=production
 $ rails server -e production -p 3000
</pre>