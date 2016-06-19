# リリース手順

1. バージョン番号を上げ、githubにcommitします。    
<pre>
$ cd enju_leaf
$ vi lib/enju_leaf/version.rb
</pre>
2. Travis CIでテストがすべて通ることを確認します。
3. 以下のコマンドでgemファイルを作成し、リリースします。    
<pre>
$ rake build
$ rake release
</pre>
