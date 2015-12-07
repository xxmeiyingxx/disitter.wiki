# Disitter
* 全てのものをディスってしまえ！
* つぶやきもほのぼの系はイラナイ！
* 『イイネ！』なんて邪道だ。Disitterは『Dis！』

# 開発の経緯
前に個人課題で使用した『文具のアオキ』を思い出し、
Railsのテキストで勉強した『Depot』というWebアプリ開発をそのまま移行させると面白いかなと提案され、
誰も反対しなかったため採用された。


# 開発者
* 池内


# 導入gem紹介
* [devise](https://github.com/plataformatec/devise)：
　　ユーザ認証(仮登録・本登録等)が使えるようになる
* [websocket-rails](https://github.com/websocket-rails/websocket-rails)：
　　サーバへの送受信が可能になりリアルタイムな動きが使えるようになる
* [annotate](https://github.com/ctran/annotate_models)：
　　schemaをmodelに書き出してくれる
* [thin](https://github.com/macournoyer/thin)：
　　Production環境でも戦える軽量サーバ
* [simplecov](https://github.com/colszowka/simplecov)：
　　コードのカバレッジを計測する
* [pg](https://rubygems.org/gems/pg)：
　　PostgreSQL リレーショナルデータベースにアクセス
* [will_paginate](https://github.com/mislav/will_paginate)：
　　プロジェクトでページネーション
* [rails-erd](http://rails-erd.rubyforge.org/)：
　　ER図の生成
* [rails_12factor](https://github.com/heroku/rails_12factor)：
　　Heroku で Rails 4 を動かす
* [bcrypt](https://github.com/codahale/bcrypt-ruby)：
　　パスワードの暗号化(基本でコメントとして導入されているからコメントアウト)


# 開発してみて


# 最後に
お疲れ様でした