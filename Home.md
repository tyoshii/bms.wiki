# REQUIRE

* php5.X
    * fuelphp 1.8
* mysql5.X

# メンテナンスモードの切り替え
```
php oil r service:out
php oil r service:in
```

* adminユーザーはメンテナンスモードでも画面を見ることが出来ます。

# 開発環境構築

https://github.com/tyoshii/bms/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89

# Deploy

## production

* masterへpushするとgithubのweb-wookからapi/deployをコール
https://github.com/tyoshii/bms/blob/staging/fuel/app/classes/controller/api/deploy.php#L35-L61

# Sendmail

* Fromには no-reply@bm-s.info を指定するようにする。