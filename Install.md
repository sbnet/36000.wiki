# Requirements

To make everything to work correctly you need the minimum version of : 

- PHP 5.5.9
- Symfony 3.1
- Composer
- node.js
- mySQL

# Installation

First you need to clone this project somewhere on your web server. Of course it must be correctly configured to run a symfony application.

Install the symfony part, might take some time because it loads all the data in the database

```
composer install
php bin/console doctrine:database:create
php bin/console doctrine:schema:update --force
php bin/console doctrine:fixtures:load
php bin/console assets:install web
php bin/console assetic:dump --env=prod
php bin/console cache:clear --env=prod
```

Then you have to create and configure the configuration files : 

```
cp app/config/parameters.yml-dist app/config/parameters.yml
```

Then add your [OpenWeatherMap](http://openweathermap.org/api) key to the file : 

```
sbnet_weather.owm.key: xxxxx-your-key-xxxxx
```

That should be enough for the symfony application, let see the node.js API server

Go in the api directory then : 

```
npm install
```

You just have to configure some files _apiConfig.js_ and _mysqlConfig.js_

You also need to run the service 

```
npm start
```

You might use something to manage the service running, I use [PM2](http://pm2.keymetrics.io/) and it does the job quite well.