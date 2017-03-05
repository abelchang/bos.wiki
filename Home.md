重建laravel環境

# 還原vendor目錄

`composer install`

如果沒有 cache/service.ph

`cd bootstrap/`

`mkdir cache`

`cd.. `

`composer install or sudo composer install`

# 還原.env
`
cp .env.example .env`

`php artisan key:generate
`

只單純從.env.example複製而來的.env還無法執行Laravel，因為.env.example的APP_KEY為SomeRandomString，必須下php artisan key:generate重新產生APP_KEY。

# 重建資料庫

`
php artisan migrate`

`php artisan db:seed
`

