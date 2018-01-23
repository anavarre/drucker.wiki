_drucker_ allows you to run the `app:import` command to import an existing Drupal 8 site.

## Pick an arbitrary site name to run the import

Before you can successfully run the import, you'll have to come up with the **same arbitrary site name for your database dump and codebase**.

### Rename and place your database dump

Rename your database dump to `[sitename].sql[.gz]`, where `[sitename]` is the arbitrary site name you'd like to go with. Importing both `.sql` or `.sql.gz` files works equally well. Then, place it under `/var/www/html/import` (or the custom path to your local database directory. See below.)

### Rename and place your codebase

Rename your codebase to `[sitename]`, where `[sitename]` is the arbitrary site name you'd like to go with. Then, place it under `/var/www/html/import` (or the custom path to your local sites directory. See below.)

Your database dump and codebase should thus look something like:

```
/var/www/html/import
|--> mysite.sql[.gz] (your database dump)
|--> mysite (your codebase and files)         
```

## Run the import

```
$ drucker app:import [sitename]
```

Import operations are really simple. Your database dump will be automatically imported, your codebase and files placed in the file system so that Apache can serve pages, and you'll get a new Apache vHost created such as your site is available at the `http(s)://[sitename].local` URL.

## Reminder about the local path

When you run `drucker` for the first time, it'll prompt you with a local path to store sites. By default, this path is `/var/www/html`.