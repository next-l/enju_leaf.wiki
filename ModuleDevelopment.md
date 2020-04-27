## モジュール開発

個別のモジュールのテストは、以下の手順で行います。``enju_library``モジュールを例にしています。

1. モジュールを``git clone``で取得します。

    ```sh
    $ git clone git@github.com:next-l/enju_library.git
    $ cd enju_library
    ```

1. 開発用のSolrを起動します。

    ```
    $ RAILS_ENV=test rake app:sunspot:solr:start
    ```

1. テストを実行します。

    ```
    $ rake
    ```

1. 開発用のSolrを停止するには、以下のコマンドを実行します。

    ```
    $ RAILS_ENV=test rake app:sunspot:solr:stop
    ```