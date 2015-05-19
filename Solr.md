Solr 5.x系での動作は未検証です。

## SunspotでSolr Cellを使用してテキストを抽出する

### sunspot_solr

solrにlibディレクトリを追加します。

```sh
$ cd ~/enju
$ mkdir solr/lib
```

sunspot_solr-2.2.0では、Solr-4.2.0を使用しているため、solr-4.2.0.tgz をダウンロードして展開し、必要なjarをコピーします。

```sh
$ wget https://archive.apache.org/dist/lucene/solr/4.2.0/solr-4.2.0.tgz
$ tar zxvf solr-4.2.0.tgz
$ cd solr-4.2.0
$ cp dist/solr-cell-4.2.0.jar ~/enju/solr/lib/
$ cp contrib/extraction/lib/* ~/enju/solr/lib/
```

enju_leafとSolrを再起動します。

動作確認を行います。ここではproduction環境を例とし、テキストを抽出するファイルをexample.pdfとします。

```
$ curl "http://localhost:8983/solr/default/update/extract?extractOnly=true&wt=ruby" -F "myfile=@example.pdf"
```

正常にテキストが抽出できていれば、以下のメソッドで、Manifestationに添付したファイルから抽出したテキストが、manifestationsテーブルのfulltextカラムに保存されるようになります。

```sh
$ rails c production
```
```ruby
> manifestation = Manifestation.first
> manifestation.extract_text
```