**ChessMate:** 

Web-based chess application hosting live games between human/computer opponents, written primarily in PHP/JavaScript & developed under the Symfony2 framework.

**Installation:**

Running downloaded source code on localhost requires installation of third
party assets using Composer. Instructions for installation of Composer can be
found at: https://getcomposer.org/download/

Source code can be compiled by navigating to cm1-master\ChessMate from a
terminal/command prompt and running the following commands:

composer update

php app/console assets:install

php app/console assetic:dump

php app/console doctrine:database:create

php app/console doctrine:schema:update --force

php app/console doctrine:fixtures:load
