* ディレクトリ概説

ディレクトリ | 概要
------------|----
public/index.php | index.php
public/js | javascriptはこの下
public/css | cssはこの下

ディレクトリ | 概要
------------|-------
fuel/core | fuelのコアライブラリ
fuel/packages | composerとかでインストールされるパッケージ
fuel/app | アプリケーションディレクトリ。この下を開発するよ。通称APPPATH

ディレクトリ | 概要
-----------|--------
fuel/app/config | 設定ファイル。ルーティング（route.php)とかDB接続とか
fuel/app/classes/controller | コントローラー。
fuel/app/classes/model | モデル。
fuel/app/views | 表示系。
fuel/app/log | ログがこの下に日付ごとにはかれます。
fuel/app/tasks | php oil refine で実行できるタスクがあります

* PC/モバイルの出し分け

```php
# 通常のView
$view = View::forge('index.twig');
    # 何か処理
return Response::forge($view);

# views/smartphone以下にファイルが有ればそれを見るようになる
# なければviews/以下で見る。
# よって、基本Themeで置き換えれば良い。
$view = Theme::instance()->view('index.twig');
    # 何か処理
return Response::forge($view);
```