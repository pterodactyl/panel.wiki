Upgrading from 0.1.2 to 0.2.0 is an easy process.

1. In the **current panel directory** download the new files, or download these files locally and upload them to your server:
 `curl -L https://github.com/Pterodactyl/Panel/archive/v0.2.0-beta.tar.gz > v0.2.0-beta.tar.gz`
 * Unpack the files: `tar --strip-components=1 -xzvf v0.2.0-beta.tar.gz`
 * Ensure correct folder permissions: `chmod -R 755 storage/* bootstrap/cache`
 * Ensure correct file owner: `chown -R www-data:www-data *` (if it says that user doesn't exist it might be `apache`, `nginx`, or `nobody`)

2. Update the files using composer: `composer update --no-scripts; php artisan clear-compiled; php artisan optimize`

3. Run the migration tool to update the database: `php artisan migrate`

4. Update your daemon(s).

All done!