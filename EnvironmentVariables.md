## Next-L Enjuで使用する環境変数

* RAILS_ENV  
Railsの動作環境。`development`か`production`を指定

* DATABASE_URL  
PostgreSQLの接続情報
* REDIS_URL  
Redisの接続情報
* SOLR_URL  
Solrの接続情報
* ENJU_LEAF_BASE_URL  
Enjuにアクセスする際に使用するURL。初期値は`http://localhost:3000`
* ENJU_LEAF_DEFAULT_LOCALE  
既定の表示言語。初期値は`ja`
* ENJU_LEAF_TIME_ZONE  
タイムゾーン。初期値は`Asia/Tokyo`