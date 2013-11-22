[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。後で使用するMemcacheアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

新しいアプリケーションを作成します。HerokuではPostgreSQLを使用します。

```bash
$ gem install bundler rails -v 3.2.15
$ rails _3.2.15_ new enju_heroku -m https://gist.github.com/5357321.txt -d postgresql --skip-bundle
```

Gemfileを編集します。

```bash
$ cd enju_heroku
$ vi Gemfile
```

```ruby
gem 'charlock_holmes_bundle_icu' # この行を追加
# OS X Mavericksの場合は次の行を追加。行頭の"#"は削除すること
# gem 'charlock_holmes', github: "tooky/charlock_holmes", branch: "bundle-icu"

gem 'memcachier' # この行を追加
gem 'rails_12factor' # この行を追加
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
$ ENJU_ENV=production rails g enju_leaf:quick_install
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

HerokuのPostgresqlとMemcachierアドオンを追加します。

```bash
$ heroku addons:add memcachier:dev
$ heroku addons:add heroku-postgresql:hobby-dev
#利用者20名、資料1,000件程度でもFreeプランでは足りないため1つ上のオプションをお勧めします。 
# $ heroku addons:add heroku-postgresql:hobby-basic
```

次に、Amazon EC2上のサーバにログインします。今回はAmazon Linux AMI 64bitを使用し、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。Security Groupの設定で、TCPの8080番ポートを通過させるのを忘れないでください。
ec2key.pemは.sshディレクトリに置きます。

```bash
$ scp -r solr ec2-user@ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:~/ -i ~/.ssh/ec2key.pem
$ ssh ec2-user@ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -i ~/.ssh/ec2key.pem
```

必要なソフトウェアを用意します。

```bash
# ここからAmazon EC2のサーバでの作業
$ sudo yum install tomcat7
$ wget http://ftp.riken.jp/net/apache/lucene/solr/4.5.0/solr-4.5.0.tgz
$ tar zxvf solr-4.5.0.tgz
$ sudo cp solr-4.5.0/example/webapps/solr.war /usr/share/tomcat7/webapps/
$ sudo cp -a solr-4.5.0/example/lib/ext/*  /usr/share/tomcat7/lib/
$ sudo cp -a solr-4.5.0/example/resources/log4j.properties /usr/share/tomcat/lib/
```

Solrの設定ファイルを作成します。

```bash
$ sudo cp -a ~/solr /usr/share/tomcat7/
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

この状態で、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:8080 にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。config/sunspot.yml を編集します。

```yaml
production:
  solr:
    hostname: ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com # localhostから変更
    port: 8080 # 8983から変更
    log_level: WARNING
    path: /solr/default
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
$ heroku run rake db:seed
$ heroku run rake enju_leaf:create_initial_index
$ heroku restart
```

http://enju-sample.herokuapp.com をWebブラウザで開きます。