`drucker` allows you to run the `app:import [site,...]` command to import an existing Drupal 8 site. It works well if you follow the below process.

## Decide which sitename you wish to use

You need to come up with a sitename to run the import. It can be any string, but keep in mind the command you need to run should be similar to:

```
$ drucker app:import [sitename]
```

This means `[sitename]` is an arbitrary string and `drucker` will try to import your site and create a new docroot and database with this string. But in order to achieve that, you need to first rename your database and codebase with that arbitrary string. E.g.

```
/var/www/html/import
|--> mysite.sql[.gz] (your database dump)
|--> mysite (your codebase and files)         
```

## Reminder about the local path

When you run `drucker` for the first time, it'll prompt you with a local path to store sites. By default, this path is `/var/www/html` - You might have noticed there's an `import` directory under `/var/www/html`. This is what we need to import sites. E.g. with:

```
$ drucker app:import mysite
```

## Add your database

To make sure your database is going to be importable, rename your database dump with the form `[sitename].sql[.gz]`. Then, place it under `/var/www/html/import` (or the path to your local sites directory)

## Add your codebase and files

Rename your codebase to the arbitrary sitename you've decided to go with above. Then, place it under `/var/www/html/import` (or the path to your local sites directory)