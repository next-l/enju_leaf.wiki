## Next-L Enjuで使用する環境変数

以下の値は、環境変数、もしくは`.env`ファイルで指定します。設定の変更には、アプリケーションの再起動が必要です。

* RAILS_ENV  
Railsの動作環境。`development`か`production`を指定。初期値は`production`
* DATABASE_URL  
PostgreSQLの接続情報
* REDIS_URL  
Redisの接続情報
* SOLR_URL  
Solrの接続情報
* ENJU_LEAF_BASE_URL  
Enjuにアクセスする際に使用するURL。初期値は`http://localhost:8080`
* ENJU_LEAF_DEFAULT_LOCALE  
既定の表示言語。初期値は`ja`
* ENJU_LEAF_TIME_ZONE  
タイムゾーン。初期値は`Asia/Tokyo`
* ENJU_LEAF_ACTION_MAILER_DELIVERY_METHOD  
メールの送信方法。初期値は`test`。実際にメールを送信する際は`smtp`に変更する
* ENJU_LEAF_BIND_ADDRESS
Enjuで使用するnginxのバインドするIPアドレス。既定値は`127.0.0.1`で、localhostからのアクセスのみを受け付ける。Enjuを他のホストからアクセスできるように場合は`0.0.0.0`に変更する

設定ファイルのテンプレートは [.env.template](https://github.com/next-l/enju_leaf/blob/main/.env.template) にあります。