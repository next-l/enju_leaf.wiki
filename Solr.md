## SunspotでSolr Cellを使用してテキストを抽出する

sunspot-2.1.0での例です。

solrにlibディレクトリを追加します。

```sh
$ cd ~/enju
$ mkdir solr/lib
```

solr-4.6.0.tgz を展開し、必要なjarをコピーします。

```sh
$ tar zxvf solr-4.6.0.tgz
$ cd solr-4.6.0
$ cp dist/solr-cell-4.6.0.jar ~/enju/solr/lib/
$ cp contrib/extraction/lib/* ~/enju/solr/lib/
```

enju_leafとSolrを再起動します。

動作確認を行います。

```
$ curl "http://localhost:8982/solr/development/update/extract?extractOnly=true&wt=ruby" -F "myfile=@example.pdf"
```

TODO: インデックス作成時にcurlを実行して抽出処理を実行する
