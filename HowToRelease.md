# リリース手順

1. GemfileにgithubのURLを指定したモジュールが含まれていないことを確認します。
2. バージョン番号を上げ、githubにcommitします。    
<pre>
$ cd enju_leaf
$ vi lib/enju_leaf/version.rb
</pre>
3. Travis CIでテストがすべて通ることを確認します。
4. 以下のコマンドでgemファイルを作成し、リリースします。    
<pre>
$ rake build
$ rake release
</pre>
5. 以上の作業をモジュールごとに繰り返します。