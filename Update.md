# アップデート (Update)

<pre>
$ cd enju_leaf
$ git pull origin 1.0
$ bundle update
$ rake db:migrate RAILS_ENV=production
$ mv public/javascripts/include.js public/javascripts/include.js.backup
$ mv public/stylesheets/include.css public/stylesheets/include.css.backup
</pre>

の後、Webサーバを再起動してください。 Restart the web server.