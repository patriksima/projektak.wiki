# Requirement

PHP framework: [Laravel 5.3](https://laravel.com/)

Template: [Google Material Design](https://getmdl.io)

Git Flow: https://github.com/petervanderdoes/gitflow-avh/wiki/Installation

# Setup
At first stop your LAMP if is running.

`git clone your-fork`

`git submodule update --init --recursive`

`cd laradock`

`docker-compose up -d  nginx mysql phpmyadmin`

`docker-compose exec workspace bash`

`cp .env.sample .env`

`APP_URL=http://local.projektak.com`

`DB_HOST=mysql`

`DB_DATABASE=homestead`

`DB_USERNAME=homestead`

`DB_PASSWORD=secret`


Setup Facebook, Github and Pusher API keys and secrets

Set hosts
`127.0.0.1  local.projektak.com`

Run
`composer self-update`

`composer install`

`npm update`


`mkdir -p storage/framework/{cache,sessions,views}`

`chmod -R 0777 storage`

`chmod -R 0777 bootstrap/cache/`


`php artisan migrate:refresh --seed`

`php artisan cache:clear && composer dump-autoload`


Open your browser and enter http://local.projektak.com
