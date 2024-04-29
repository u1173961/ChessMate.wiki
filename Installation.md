Web-based chess application hosting live games between human/computer opponents, written primarily in PHP/JavaScript & developed under the Symfony2 framework (updated to 3.4).

**Installation:**  
Running downloaded source code on localhost requires installation of third
party assets using Composer. Instructions for installation of Composer can be
found at: https://getcomposer.org/download/  
Source code can be compiled by navigating to the containing directory from a
terminal/command prompt and running the following commands:  

composer install

php bin/console assets:install  
php bin/console assetic:dump  
php bin/console doctrine:database:create  
php bin/console doctrine:schema:update --force  
php bin/console doctrine:fixtures:load  
