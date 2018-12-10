# --

PHP framework: [Laravel 5.3](https://laravel.com/)

Template: [Google Material Design](https://getmdl.io)

Icons: [https://material.io/icons/](https://material.io/icons/)

Git Flow: https://github.com/petervanderdoes/gitflow-avh/wiki/Installation

# Setup
At first stop your LAMP if is running.

Edit hosts file and set your project url, for example:

`127.0.0.1  local.projektak.com`


Clone your fork:

`git clone your-fork`

Checkout develop branch:

`git checkout develop`

Init and update submodules (laradock):

`git submodule update --init --recursive`

Run Docker environment:

`cd laradock`

`docker-compose up -d  nginx mysql phpmyadmin`

Go into Docker container:

`docker-compose exec workspace bash`


Setup app:

`cp .env.sample .env`

Edit .env file and set:

`APP_URL=http://local.projektak.com`

`DB_HOST=mysql`

`DB_DATABASE=homestead`

`DB_USERNAME=homestead`

`DB_PASSWORD=secret`

Setup Facebook, Github and Pusher API keys and secrets


From terminal/console in Docker run:

`mkdir -p storage/framework/{cache,sessions,views}`

`chmod -R 0777 storage`

`chmod -R 0777 bootstrap/cache/`


Install dependencies:

`composer self-update`

`composer install`

`npm update`


Set-up database:

`php artisan migrate:refresh --seed`

`php artisan cache:clear && composer dump-autoload`


and finally open your browser and enter http://local.projektak.com


##phpMyAdmin

http://localhost:8080/