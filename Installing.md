# Installing Pterodactyl Panel
This panel is still under development and *should not* be used on a live environment. This documentation is still fairly rough so if you are not comfortable working around the command line on Linux environments we suggest steering away for the time being.

## Dependencies
* PHP `5.5.9+` (we highly recommend PHP `7`); the extensions below should also be installed, and are most likely auto-installed when you install PHP.
  * PHP CLI Extension
  * OpenSSL PHP Extension
  * PHP GD Extension (`php7.0-gd`)
  * PDO PHP Extension
  * Mbstring PHP Extension
  * Tokenizer PHP Extension
  * BCMath PHP Extension (`php7.0-bcmath`)
  * Dom PHP Extension (`php7.0-dom` [or `php7.0-xml`])
* MySQL `5.6+` (MariaDB of equivalent version is fine)
* `nginx` or `apache`
* `curl`
* `tar` or `zip`
* `git`

## Installing
In the location of your choosing (usually `/var/www/<domain>/html`) download the file bundle from the Github releases.

```
~$ curl -L https://github.com/Pterodactyl/Panel/archive/v0.3.0-beta.tar.gz > v0.3.0-beta.tar.gz
~$ tar --strip-components=1 -xzvf v0.3.0-beta.tar.gz
~$ chmod -R 755 storage/* bootstrap/cache
~$ chown -R www-data:www-data *
```

You will then need to run a few commands to install the necessary dependencies for the panel.

```
~$ curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
~$ composer setup
```

This will install required dependencies for the panel, as well as configure the application key and setup your `.env` file. You might get asked for a Github OAuth Token. In the event that happens you will need to login to your account on here and generate one. The error message walks you through what you need to do. *Please note that future versions of the panel will come pre-packaged with these files and not require this step.*

Now, you need to go into your `.env` file (**not `.env.example`**) and edit some configuration settings.
  1. You should update `MAIL_DRIVER` and associated settings so that we can send mail from this instance. If you want to use PHP's default mail engine change the `MAIL_DRIVER` to be `mail`. The SMTP settings are self-explanatory.
    * If you want to use Mailgun to send emails, change `MAIL_DRIVER` to be `mailgun` and then add `MAILGUN_DOMAIN` and `MAILGUN_KEY` to the `.env` file. To use Mandrill change `MAIL_DRIVER` to be `mandrill` and then add `MANDRILL_SECRET` to the `.env` file. For those of you using Postmark it is supported, but you will have to use their SMTP settings to send email.

## Setting Up MySQL
Great! Now we have updated our configuration files and are ready to get those tables made. First, run the command below — in the panel directory — to make all of the necessary tables.

```
~$ php artisan migrate
```

Awesome, now our tables are all made. We need to add some data manually while this panel is in beta though. Using the method of your choice, run the commands below:

```sql
INSERT INTO `services` (`id`, `name`, `description`, `file`, `executable`, `startup`, `created_at`, `updated_at`)
VALUES
	(1,'Minecraft','MC Desc.','minecraft','java','-Xms128M -Xmx{{SERVER_MEMORY}}M -jar {{SERVER_JARFILE}}','2015-01-12 12:12:12','2015-01-12 12:12:12'),
	(2,'Source Engine','The Source Dedicated Server or SRCDS is a tool that runs the server component of a Source game without the client component. In other words, it simulates the game without drawing it. SRCDS is chiefly used by server providers who want to serve up as many games from the same computer as they can.','srcds','./srcds_run','-game {{SRCDS_GAME}} -console -port {{SERVER_PORT}} -strictportbind -norestart','2016-02-12 22:57:40','2016-02-15 13:45:07');
```

```sql
INSERT INTO `service_options` (`id`, `parent_service`, `name`, `description`, `tag`, `docker_image`, `executable`, `startup`, `created_at`, `updated_at`)
VALUES
	(1,1,'Vanilla','Vanilla','vanilla','quay.io/pterodactyl/minecraft:latest',NULL,NULL,'2015-01-12 12:12:12','2015-01-12 12:12:12'),
	(2,2,'Insurgency','Insurgency Dedicated Server','srcds','quay.io/pterodactyl/srcds',NULL,'-game {{SRCDS_GAME}} -console -port {{SERVER_PORT}} +map {{SRCDS_MAP}} -strictportbind -norestart','2016-02-12 22:58:38','2016-02-20 15:57:16'),
	(3,2,'Team Fortress 2','Team Fortress 2 is a team-based first-person shooter multiplayer video game developed and published by Valve Corporation. It is the sequel to the 1996 mod Team Fortress for Quake and its 1999 remake.','srcds','quay.io/pterodactyl/srcds',NULL,'-game {{SRCDS_GAME}} -console -port {{SERVER_PORT}} +map {{SRCDS_MAP}} -strictportbind -norestart','2016-02-12 22:58:38','2016-02-20 15:57:11'),
	(4,2,'Custom Game','Allows running a custom SRCDS game.','srcds','quay.io/pterodactyl/srcds',NULL,NULL,'2016-02-12 22:58:38','2016-02-12 22:58:38');
```

```sql
INSERT INTO `service_variables` (`id`, `option_id`, `name`, `description`, `env_variable`, `default_value`, `user_viewable`, `user_editable`, `required`, `regex`, `created_at`, `updated_at`)
VALUES
	(1,1,'Server Jar File','The name of the server jarfile to run the server with.','SERVER_JARFILE','server.jar',1,1,1,'/^([\\w\\d._-]+)(\\.jar)$/','2015-01-12 12:12:12','2015-01-12 12:12:12'),
	(2,1,'Version','The version of Minecraft Vanilla to install. Use \"latest\" to install the latest version.','VANILLA_VERSION','latest',1,1,1,'/^(latest|[a-zA-Z0-9_\\.-]{5,6})$/','2016-01-04 03:48:53','2016-01-04 03:48:53'),
	(3,2,'Game ID','something','SRCDS_APPID','17705',1,0,1,'/^(17705)$/','2016-02-12 22:59:31','2016-02-21 00:03:09'),
	(4,2,'Game Name','','SRCDS_GAME','insurgency',1,0,1,'/^(insurgency)$/','2016-02-12 23:01:29','2016-02-12 23:01:29'),
	(5,3,'Game ID','sometimes we don\'t descript','SRCDS_APPID','232250',1,0,1,'/^(232250)$/','2016-02-12 23:07:17','2016-02-15 15:17:52'),
	(6,3,'Game Name','','SRCDS_GAME','tf',1,0,1,'/^(tf)$/','2016-02-12 23:07:17','2016-02-12 23:07:17'),
	(7,4,'Game ID','','SRCDS_APPID','',1,0,1,'/^(\\d){1,6}$/','2016-02-12 23:07:17','2016-02-12 23:07:17'),
	(8,4,'Game Name','','SRCDS_GAME','',1,0,1,'/^(.*)$/','2016-02-12 23:07:17','2016-02-12 23:07:17'),
	(9,3,'Default Map','The default map to use for this server.','SRCDS_MAP','cp_dustbowl',1,1,1,'/^(\\w{1,20})$/','2016-02-13 21:21:33','2016-02-15 15:13:58'),
	(10,2,'Default Map','','SRCDS_MAP','sinjar',1,1,1,'/^(\\w{1,20})$/','2016-02-13 21:21:33','2016-02-13 21:21:33');
```

## Create an Account
We now need to add an account for ourselves on the panel. To do this, simply run the command below and follow the prompts.

```
~$ php artisan pterodactyl:user
```

## Configure Webserver
### Nginx
Place the file below — replacing `<domain>` with your domain — in `/etc/nginx/sites-available` as `pterodactyl.conf`.

```
server {
    listen 80;
    server_name <domain>;
    root "/var/www/<domain>/html/public";
    index index.html index.htm index.php;
    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/pterodactyl.app-error.log error;

    sendfile off;

    client_max_body_size 100m;

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Now, we just need to symlink the file to `sites-enabled` and restart nginx by running the command below.

```
~$ sudo ln -s /etc/nginx/sites-available/pterodactyl.conf /etc/nginx/sites-enabled/pterodactyl.conf
~$ service nginx restart
```

### Apache
Place the file below — replacing `<domain>` with your domain — in `/etc/apache2/sites-available` as `pterodactyl.conf`.

```
<VirtualHost *:80>
  ServerName <domain>
  DocumentRoot "/var/www/<domain>/html/public"
  <Directory "/var/www/<domain>/html/public">
    AllowOverride all
  </Directory>
</VirtualHost>
```

Now, we just need to symlink the file to `sites-enabled` and restart apache by running the command below.
```
~$ sudo ln -s /etc/apache2/sites-available/pterodactyl.conf /etc/apache2/sites-enabled/pterodactyl.conf
~$ service apache2 restart
```

## Queue Listener
We make use of Queues to make the application faster and handle sending emails and other actions in the background. You will need to setup the queue worker for these actions to be processed. For now, see [the Laravel documentation](https://laravel.com/docs/5.2/queues#running-the-queue-listener) while we work on our own documentation for it.

## All Done!
Congratulations! If everything worked properly you should now be able to go to `<domain>` in your browser and see the panel and login with the account you made above.