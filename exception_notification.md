# エラー・例外通知

エラー・例外通知の設定方法です。

* config/application.rb

以下の4行のコメントを外し、メールアドレスを書き換えます。

```ruby
    #config.middleware.use '::ExceptionNotifier',
    #  :email_prefix => "[EnjuLeaf] ",
    #  :sender_address => %{"notifier" <notifier@example.com>},
    #  :exception_recipients => %w{exceptions@example.com}`
```

* config/environments/production.rb

以下の10行のコメントを外し、SMTPサーバやユーザ名・パスワード（認証が必要な場合）を指定します。

```ruby
  #config.action_mailer.delivery_method = :smtp
  #config.action_mailer.smtp_settings = {
  #  :address              => "smtp.example.jp",
  #  :port                 => 587,
  #  :domain               => 'library.example.jp',
  #  :user_name            => '<username>',
  #  :password             => '<password>',
  #  :authentication       => 'plain',
  #  :enable_starttls_auto => true
  #}
```

## 設定例

```ruby
  config.middleware.use '::ExceptionNotifier',
    :email_prefix => "[EnjuLeaf] ",
    :sender_address => %{"notifier" <youraddress@example.jp>},
    :exception_recipients => %w{youraddress@example.jp tanabe@mwr.mediacom.keio.ac.jp}

  config.action_mailer.delivery_method = :smtp
  config.action_mailer.smtp_settings = {
    :address              => "smtp.example.jp",
    :port                 => 25,
    :domain               => 'library.example.jp',
    :user_name            => 'tanabe',
    :password             => 'hogehoge',
    :authentication       => 'plain',
    :enable_starttls_auto => true
  }
```