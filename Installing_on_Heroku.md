[Heroku](http://www.heroku.com/)のアカウントを取得し、[Heroku Tookbelt](https://toolbelt.heroku.com/)をインストールします。また、Herokuのアカウントにクレジットカードの情報を登録しておいてください。後で使用するMemcacheアドオンの追加に必要です（以下の手順の場合、アドオンの利用料金は無料です）。

次に、Solrを動作させる検索サーバを用意します。Herokuの[Websolrアドオン](https://addons.heroku.com/catalog/websolr)を使用する方法もありますが、最小のプランでも月20ドルかかるため、今回は自分で検索サーバを用意します。HerokuはAmazon EC2のUS Eastリージョンで動作しているため、同じくAmazon EC2のUS Eastリージョンにサーバを作成するのがおすすめです。Microインスタンスであれば月10ドル程度（Reserved Instanceを使用）で運用できます。

新しいアプリケーションを作成します。HerokuではPostgreSQLを使用します。

```bash
$ rails new enju_heroku -d postgresql --skip-bundle
$ cd enju_heroku
```

Herokuではcharlock_holmes（文字コード判別・変換に使用するライブラリ）が使用できません。

初期設定ファイルを作成し、依存ライブラリをインストールします。

```bash
$ gem install bundler
$ bundle
```

初期設定ファイルをコピーし、CSSとJavaScriptのキャッシュを作成します。

```bash
$ rails g enju_leaf:setup
$ rake db:migrate RAILS_ENV=production
$ RAILS_ENV=production rails g enju_leaf:quick_install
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

次に、Amazon EC2上のサーバにログインします。ここでは、作成したサーバのホスト名を ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com 、作成したsshキーをec2key.pemとします。

```bash
$ scp -r solr ec2-user@ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com:~/ -i ~/.ssh/ec2key.pem
$ ssh ec2-xxx-xxx-xxx-xxx.compute-1.amazonaws.com -l ec2-user -i ~/.ssh/ec2key.pem
```


```bash
# ここからAmazon EC2のサーバでの作業
$ sudo yum install tomcat7 git
$ wget http://ftp.riken.jp/net/apache/lucene/solr/3.6.2/apache-solr-3.6.2.tgz
$ tar zxvf apache-solr-3.6.2.tgz
$ sudo cp apache-solr-3.6.2/example/webapps/solr.war /var/lib/tomcat7/webapps/
$ sudo cp -a ~/solr /var/lib/tomcat7/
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

ローカルでの作業に戻ります。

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