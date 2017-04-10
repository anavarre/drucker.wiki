`drucker` supports the `--composer` parameter to create a new composer-based build from a `composer.json` [template file](https://github.com/anavarre/drucker/blob/master/orchestration/files/composer-template.json). If you have your own `composer.json` file, just place it in the webroot (`/var/www/html`) and `drucker` will pick it up.

E.g.

```
$ ls -l
total 24
drwxr-sr-x  2 drucker www-data    23 Apr  7 12:02 adminer
-rw-r-Sr--  1 drucker www-data 10701 Apr  7 08:21 composer.json
drwxr-sr-x  5 drucker www-data    65 Apr 10 10:35 drucker
drwxr-xr-x  3 drucker www-data    22 Apr  7 11:01 import
-rw-r-Sr--  1 drucker www-data 10701 Jan 12 08:21 index.html
drwxr-sr-x 11 drucker www-data  4096 Apr  7 12:19 phpmyadmin
```