Upgrading from 0.2.0 to 0.3.0 is an easy process.

1. Take the panel down for maintenance; In the **current panel directory** run `php artisan down`

1. In the **current panel directory** download the new files, or download these files locally and upload them to your server:
 `curl -L https://github.com/Pterodactyl/Panel/archive/v0.3.0-beta.tar.gz > v0.3.0-beta.tar.gz`
 * Unpack the files: `tar --strip-components=1 -xzvf v0.3.0-beta.tar.gz`
 * Ensure correct folder permissions: `chmod -R 755 storage/* bootstrap/cache`
 * Ensure correct file owner: `chown -R www-data:www-data *` (if it says that user doesn't exist it might be `apache`, `nginx`, or `nobody`)

2. Update the files using composer: `composer update --no-scripts; php artisan clear-compiled; php artisan optimize`

3. Run the migration tool to update the database: `php artisan migrate`
  * If you are running on a "live" environment (or production) it will ask if you are sure, you can say yes.

1. In the **current panel directory** run `php artisan up` to make the panel accessible again.

4. Update your daemon(s).

All done!