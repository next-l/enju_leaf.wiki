[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。後で使用するMemcacheアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

新しいアプリケーションを作成します。HerokuではPostgreSQLを使用します。

```bash
$ gem install bundler rails
$ rails new enju_heroku -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
```

Gemfileを編集します。

```bash
$ cd enju_heroku
$ vi Gemfile
```

```ruby
# コメントを削除
gem 'unicorn'

# 以下の2行を追加
gem "memcachier"
gem "rails_12factor"
```

依存ライブラリをインストールします。

```bash
$ bundle update
```

インストールスクリプトを実行します。このとき、ローカルのコンピュータでPostgreSQLが起動していなければなりません。

```bash
$ vi config/database.yml # PostgreSQLの接続情報を修正
$ rake db:create:all
$ rails g enju_leaf:setup
$ RAILS_ENV=production rails g enju_leaf:quick_install
```

Heroku上にアプリケーションを作成します。ここではenju-sampleという名前で作成します。

```bash
$ heroku login
$ heroku create enju-sample
Creating enju-sample... done, stack is cedar
http://enju-sample.herokuapp.com/ | git@heroku.com:enju-sample.git
$ git init
$ git remote add heroku git@heroku.com:enju-sample.git
```

HerokuのPostgresql, Memcachier, RedisCloudアドオンを追加します。

```bash
$ heroku addons:create heroku-postgresql:hobby-dev
#利用者20名、資料1,000件程度でもFreeプランでは足りないため1つ上のオプションをお勧めします。 
# $ heroku addons:create heroku-postgresql:hobby-basic
$ heroku addons:create memcachier:dev
$ heroku addons:create heroku-redis:hobby-dev
```

Herokuでcharlock_holmesを使用するための設定を行います。

```bash
$ heroku config:set BUILDPACK_URL=https://github.com/heroku/heroku-buildpack-multi.git
```

.buildpack というファイルを作成します。

```bash
$ vi .buildpack
```

以下の内容を .buildpack に追記します。

```
https://github.com/rcaught/heroku-buildpack-cmake
https://codon-buildpacks.s3.amazonaws.com/buildpacks/frederick/heroku-buildpack-ruby.tgz
```

gitリポジトリに追加します。

```bash
$ git add .buildpack
```

次に、Amazon EC2上のサーバにログインします。今回はAmazon Linux AMI 64bitを使用し、作成したサーバのパブリックIPを xxx.xxx.xxx.xxx、作成したsshキーをec2key.pemとします。
Security Groupの設定で、TCPの8080番ポートを通過させるのを忘れないでください。
ec2key.pemは.sshディレクトリに置きます。

```bash
$ chmod 400 ~/.ssh/ec2key.pem
```

Solrの設定ファイルを、EC2上のサーバにコピーします。

```bash
$ scp -i ~/.ssh/ec2key.pem -r enju_heroku/solr/conf/ ec2-user@xxx.xxx.xxx.xxx:~/
```

EC2上のサーバにログインします。

```bash
$ ssh -i ~/.ssh/ec2key.pem ec2-user@xxx.xxx.xxx.xxx
```

必要なソフトウェアを用意します。

```bash
# ここからAmazon EC2のサーバでの作業
$ sudo yum install tomcat7
$ wget http://ftp.riken.jp/net/apache/lucene/solr/4.10.4/solr-4.10.4.tgz
$ tar zxvf solr-4.10.4.tgz
$ sudo cp solr-4.10.4/example/webapps/solr.war /usr/share/tomcat7/webapps/
$ sudo cp -a solr-4.10.4/example/lib/ext/*  /usr/share/tomcat7/lib/
$ sudo cp -a solr-4.10.4/example/resources/log4j.properties /usr/share/tomcat7/lib/
```

Solrの設定ファイルを作成・コピーします。

```bash
$ sudo cp -a solr-4.10.4/example/solr /usr/share/tomcat7/
$ sudo cp ~/conf/* /usr/share/tomcat7/solr/collection1/conf/ # enju_leafで使用するsunspotの設定ファイル
$ sudo chown -R tomcat /usr/share/tomcat7/solr/
$ sudo vi /etc/tomcat7/Catalina/localhost/solr.xml
```

solr.xmlは以下の内容で作成します。

```xml
<?xml version="1.0" encoding="utf-8"?>
<Context docBase="/usr/share/tomcat7/webapps/solr.war" debug="0" crossContext="true">
  <Environment name="solr/home" type="java.lang.String" value="/usr/share/tomcat7/solr" override="true"/>
</Context>
```

SolrをTomcat経由で起動します。

```bash
$ sudo /etc/init.d/tomcat7 start
$ sudo chkconfig tomcat7 on
$ exit
# ここまでAmazon EC2のサーバでの作業
```

この状態で、 http://xxx.xxx.xxx.xxx:8080/solr/ にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。config/sunspot.yml を編集します。

```yaml
production:
  solr:
    hostname: xxx.xxx.xxx.xxx # localhostから変更
    port: 8080 # 8983から変更
    log_level: WARNING
    path: /solr/collection1 # defaultから変更
```

config/unicorn.rb を以下の内容で作成します。

```ruby
# config/unicorn.rb
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 15
preload_app true

before_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn master intercepting TERM and sending myself QUIT instead'
    Process.kill 'QUIT', Process.pid
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.connection.disconnect!
end

after_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn worker intercepting TERM and doing nothing. Wait for master to send QUIT'
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.establish_connection
end
```

Procfileを以下のように編集します。

```ruby
# 変更前: web: bundle exec rails s
web: bundle exec unicorn -p $PORT -c ./config/unicorn.rb
```

リポジトリにファイルを追加し、コミットします。

```bash
$ git add .
$ git rm -r --cache solr
$ git commit -a
```

Herokuにデプロイします。

```bash
$ git push heroku master
```

データベースを作成し、初期データを登録します。

```bash
$ heroku run rake db:migrate
$ heroku run rake enju_leaf:setup
$ heroku run rake enju_circulation:setup
$ heroku run rake enju_subject:setup
$ heroku run rake db:seed
$ heroku run rake environment enju_leaf:reindex RAILS_ENV=production
$ heroku restart
```

必要に応じて非同期処理用のプロセスを起動します。課金対象となるのでご注意ください。

```bash
$ heroku ps:scale resque=1
```

http://enju-sample.herokuapp.com をWebブラウザで開きます。


なお、ファイルの添付やエクスポート、インポートなど、ファイル操作が必要な機能についてはAmazon S3との連携設定が必要になります。
設定方法については [[Configuring_S3]]をご覧ください。