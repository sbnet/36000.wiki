# Requirements

To make everything to work correctly you need the minimum version of : 

- PHP 5.5.9
- Symfony 3.1
- Composer
- node.js
- mySQL

# Installation

```
cp app/config/parameters.yml-dist app/config/parameters.yml
# configure app/config/parameters.yml
composer install
app/console doctrine:database:create
app/console doctrine:schema:update --force
app/console doctrine:fixtures:load
app/console assets:install web
```
