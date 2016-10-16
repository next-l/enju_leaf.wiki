リリース前にはまずテストを行い、テストでエラーが出ていないことを確認すること。なお、テストは以下の3つの方法で確認する。

1. ローカルでのテスト（Rspec）
2. ローカルでの複数バージョンテスト（Appraisal）
3. [Travis-CI](https://travis-ci.org/)での複数バージョンテスト

なお、Appraisalによるテストは以下のコマンドで行う
```sh
   $ appraisal update
   $ appraisal rake
```

# リリース手順

1. 各モジュールのGemfileやAppraisalファイルに、githubのURLを指定したモジュールが含まれていないことを確認します。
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
なお、``rake build``実行時に作成されるパッケージファイルにはテスト時の一時ファイルやSolrインデックス等が含まれてしまうことがあるので、それらが含まれていないことを確認しておくこと（tarコマンドで中身を確認すること）。
また、``rake release``時に、rubygems.orgのアカウントにまだログインしたことがなければ、``gem release``で失敗するので、個別に``gem push``コマンドでgemsに追加すること。
<pre>
$ gem push pkg/enju_purchase_request-0.2.0.beta.2.gem
Enter your RubyGems.org credentials.
Don't have an account yet? Create one at https://rubygems.org/sign_up
   Email:   tmasao@acm.org
Password:   xxxxxxxxxxxxxx
Signed in.
Pushing gem to https://rubygems.org...
Successfully registered gem: enju_purchase_request (0.2.0.beta.2)
</pre>
5. 以上の作業をモジュールごとに繰り返します。モジュールの依存関係は以下のとおりで、下位のモジュールからリリースを行います。  

  - enju_seed
    - enju_library
      - enju_message
        - enju_event
          - enju_circulation
            - enju_inter_library_loan
      - enju_biblio
        - enju_subject
          - enju_ndl
          - enju_nii
          - enju_loc
        - enju_manifestation_viewer
        - enju_grid
        - enju_inventory
        - enju_oai
        - enju_bookmark
          - enju_question
          - enju_purchase_request
        - enju_search_log
      - enju_news

6. 各モジュールのリリースが完了し、テストが通っていることをTravis CIで確認したら、4の手順でenju_leafをリリースします。