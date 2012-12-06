[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。後で使用するMemcacheアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。

```bash
$ ssh ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -l ec2-user -i ~/.ssh/ec2key.pem
```


```bash
# ここからAmazon EC2のサーバでの作業
$ sudo yum update
$ sudo yum install tomcat7 git
$ wget http://ftp.riken.jp/net/apache/lucene/solr/3.6.1/apache-solr-3.6.1.tgz
$ tar zxvf apache-solr-3.6.1.tgz
$ git clone git://github.com/nabeta/enju_leaf.git
$ sudo cp apache-solr-3.6.1/example/webapps/solr.war /var/lib/tomcat7/webapps/
$ sudo cp -a enju_leaf/solr/ /var/lib/tomcat7/
$ sudo chown -R tomcat /var/lib/tomcat7/solr/
$ sudo vi /etc/tomcat7/Catalina/localhost/solr.xml
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<Context docBase="/var/lib/tomcat7/webapps/solr.war" debug="0" crossContext="true">
  <Environment name="solr/home" type="java.lang.String" value="/var/lib/tomcat7/solr" override="true"/>
</Context>
```

```bash
$ sudo /etc/init.d/tomcat7 start
$ sudo chkconfig tomcat7 on
$ exit
# ここまでAmazon EC2のサーバでの作業
```

この状態で、 http://ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:8080 にWebブラウザでアクセスできるかどうか確認してください。

ローカルでの作業に戻ります。enju_leafのソースコードを取得します。

```bash
$ git clone git://github.com/nabeta/enju_leaf.git
$ cd enju_leaf
```

Herokuではcharlock_holmes（文字コード判別・変換に使用するライブラリ）が使用できないので無効にします。Gemfileの40行目を編集します。

```ruby
  #gem 'charlock_holmes' # 行頭に"#"を追加する
```

初期設定ファイルを作成し、依存ライブラリをインストールします。HerokuではPostgreSQLを使用します。

```bash
$ gem install bundler
```

初期設定ファイルをコピーし、CSSとJavaScriptのキャッシュを作成します。

```bash
$ cp config/application.rb.sample config/application.rb
$ cp config/database.yml-pgsql.sample config/database.yml
$ bundle
$ rake enju:copy_config_files
$ rake enju:generate_secret_token
$ rake assets:precompile
```

Heroku上にアプリケーションを作成します。ここではenju-sampleという名前で作成します。

```bash
$ heroku login
$ heroku create enju-sample
Creating enju-sample... done, stack is cedar
http://enju-sample.herokuapp.com/ | git@heroku.com:enju-sample.git
Git remote heroku added
```

HerokuのMemcacheアドオンを追加します。

```bash
$ heroku addons:add memcache:5mb
```

Solrの接続先を、最初に作成したAmazon EC2上のサーバに変更します。config/sunspot.yml を編集します。

```yaml
production:
  solr:
    hostname: ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com # localhostから変更
    port: 8080 # 8983から変更
    log_level: WARNING
```

リポジトリにファイルを追加し、コミットします。

```bash
$ git add .
$ git commit -a
```

Herokuにデプロイします。

```bash
$ git push heroku master
```

データベースを作成し、初期データを登録します。

```bash
$ heroku run rake db:migrate
$ heroku run rake db:seed
$ heroku restart
```

http://enju-sample.herokuapp.com をWebブラウザで開きます。
