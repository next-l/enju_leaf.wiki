## SunspotでSolr Cellを使用してテキストを抽出する

sunspot-2.1.0での例です。

solr/conf/schema.xml を以下に編集します。

```xml
  <requestHandler class="solr.MoreLikeThisHandler" name="/mlt">
    <lst name="defaults">
      <str name="mlt.mintf">1</str>
      <str name="mlt.mindf">2</str>
    </lst>
  </requestHandler>

  <!-- ここから追加 -->
  <lib dir="../../../contrib/extraction/lib" regex=".*\.jar" />
  <lib dir="../../../dist/" regex="solr-cell-\d.*\.jar" />

  <requestHandler name="/update/extract" 
                  startup="lazy"
                  class="solr.extraction.ExtractingRequestHandler" >
    <lst name="defaults">
      <str name="lowernames">true</str>
      <str name="uprefix">ignored_</str>

      <!-- capture link hrefs but ignore div attributes -->
      <str name="captureAttr">true</str>
      <str name="fmap.a">links</str>
      <str name="fmap.div">ignored_</str>
    </lst>
  </requestHandler>
  <!-- ここまで追加 -->

  <!-- Admin Handlers - This will register all the standard admin RequestHandlers. -->
  <requestHandler name="/admin/" class="solr.admin.AdminHandlers" />
</config>
```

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
