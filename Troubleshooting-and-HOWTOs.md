## Avoid conflict with existing ports

1. Edit `.env` and add `WP_PORT=80` and `DB_PORT=3306` in the `.env` as default.
2. Edit `docker-compose.yml` and replace the host ports with `${WP_PORT}` and `${DB_PORT}` variables:
    ```yaml
    Services:
      wordpress:
        ...
        ports:
          - ${IP}:${WP_PORT}:80
        ...
      db:
        ...
        ports:
          - ${IP}:${DB_PORT}:3306
        ...
    ```
3. End users may then change `.env` to avoid conflict with existing web server and MySQL/MariaDB ports on their host machine.

## Enter into the running WordPress container to diagnose problems

1. Run `docker compose up`
2. Run `docker ps` to list running containers, and find the container name `riskprofiler-cms_wordpress_1`
3. Run `docker exec -it riskprofiler-cms_wordpress_1 /bin/bash` to enter the running WordPress container.

## Warning: mysqli_real_connect(): (HY000/2002): No such file or directory in /var/www/html/site/wp-includes/wp-db.php on line 1653

Cause: wp-config.php provided upstream (e.g. HabitatSeven) is not configured for our Docker

Solution: Copy wp-config-docker.php to wp-app/site/wp-config.php, and maybe run `fromdos` or `dos2unix` to strip the trailing CR.  ~No other change is required.~

* wp-config-docker.php may be found in the top-level directory of https://github.com/docker-library/wordpress, or in /usr/src/wordpress/wp-config-docker.php inside the `wordpress` Docker image.
* wp-config-docker.php inherited the CRLF line-endings from wp-config-sample.php from WordPress.

> Note: One can run `docker exec -it riskprofiler-cms_wordpress_1 /bin/bash` to examine /var/www/html/site/wp-includes/wp-db.php inside, though very few tools are available.  Instead, with the volume mapping `./wp-app:/var/www/html` defined in docker-compose.yml, we could just debug e.g. wp-app/site/wp-includes/wp-db.php from the host machine, and any code changes are reflected on the website immediately.

## White screen (WSoD) Take #1

Symptom: The web page is rendered (actual HTML code returned), with `<title>` and all, but no actual content.

Cause (in our case): Missing theme files: wp-app/site/assets/themes/fw-parent is a git submodule which has not been fetched.

Solution: On OpenDRR/riskprofiler-cms, make sure both `.gitmodules` and `wp-app/.gitmodules` exist and point to the correct repos, and run `git submodule update --init --recursive`

What about built-in themes?

* twentytwentytwo theme requires WordPress 5.9+ and is incompatible with WordPress 5.8.x that RiskProfiler.ca is currently using
* twentytwentyone theme: cannot see the menu that leads to Scenarios, Risks etc.
* twentytwenty theme works!  The top menu actually show!

## White screen (WSoD) Take #2

Still not working!  :cry:

Cause: The hostname is set to riskprofiler.demo (port 80) in the database dump provided by HabitatSeven, but I did not set these properly.

Workaround:

1. Run `sudo systemctl stop apache2` (on Linux), or stop your web server on port 80 using whatever means necessary.
2. Run `docker compose down -v` where the `-v` must be used so that changes to the `.env` to actually take effect.  (Cached copy somewhere?  Not sure...)
3. Edit `.env` and change `WP_PORT=1380` to `WP_PORT=80`, and set `IP=127.0.0.1` (in my case)
4. Edit `/etc/hosts` and make sure there is something like `127.0.0.1    localhost riskprofiler.demo`
5. Run `docker compose up`
6. Import database by running `import-wp-db.sh` (which runs `source .env` and `mysql < wp_habitatseven_riskprofiler.sql`)
7. Visit http://riskprofiler.demo/

Better solution: Find a way to change the host name and port in WordPress (using WP-CLI, Phpmyadmin or `mysql`?)

Still not working!  :sob:

Let's try firing up WP-CLI for debugging...

## How to get WP-CLI Docker to run?

See the wonderful answer by vstm at https://stackoverflow.com/a/51001043/3451096:

Edit docker-compose.yml and:

1. Add `user: xfs` so the user ID in the `wordpress:cli` image matches that of www-data in the `wordpress` image.
2. Add `command: "sleep 1h"` (or whatever command to keep the wpcli container up-and-running)

To test:

```console
$ docker exec -it riskprofiler-cms_wpcli_1 /bin/bash
bash-5.1$ wp user list
+----+------------+--------------+--------------+--------------+---------------+
| ID | user_login | display_name | user_email   | user_registe | roles         |
|    |            |              |              | red          |               |
+----+------------+--------------+--------------+--------------+---------------+
| 1  | phil       | phil         | phil@example | 2021-10-20 1 | administrator |
|    |            |              | .com         | 3:23:53      |               |
+----+------------+--------------+--------------+--------------+---------------+
```

## White screen (WSoD) Take #3

```console
bash-5.1$ wp theme status
0 installed themes:

Legend: 
bash-5.1$ wp theme list
+------+--------+--------+---------+
| name | status | update | version |
+------+--------+--------+---------+
+------+--------+--------+---------+
```

Oh.  Oh!  I copied wp-config-docker.php to wp-config.php, but did not add HabitatSeven’s customization to it, namely:

```php
define( 'WP_DEBUG_LOG', true );

$protocol = 'http';
if ( stripos ( $_SERVER['SERVER_PROTOCOL'], 'https' ) === 0 ) $protocol .= 's';

define ( 'WP_CONTENT_FOLDERNAME', 'assets' );
define ( 'WP_CONTENT_DIR', ABSPATH . WP_CONTENT_FOLDERNAME );
define ( 'WP_SITEURL', $protocol . '://' . $_SERVER['HTTP_HOST'] . '/site/' );
define ( 'WP_CONTENT_URL', WP_SITEURL . WP_CONTENT_FOLDERNAME );

define ( 'WP_DISABLE_FATAL_ERROR_HANDLER', true );
```

After:

```
bash-5.1$ wp theme status
2 installed themes:
  A fw-child  1.0
  P fw-parent 1.0

Legend: A = Active, P = Parent
bash-5.1$ wp theme list
+-----------+--------+--------+---------+
| name      | status | update | version |
+-----------+--------+--------+---------+
| fw-child  | active | none   | 1.0     |
| fw-parent | parent | none   | 1.0     |
+-----------+--------+--------+---------+
```

and... Hurray!  http://riskprofiler.demo/ is working on my local machine!

## Why is wp-app/wp-config.php generated when I run `docker compose up`?

Examining <https://github.com/docker-library/wordpress>, we see:

1. In Dockerfile:
    ```Dockerfile
    COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/
    ```
2. docker-entrypoint.sh tries to find wp-config-docker.php in wp-app/, then in /usr/src/wordpress/ ... (TODO: what is the difference between the two?), then convert `'put your unique phrase here'` into actual random keys and salts.

Note that since HabitatSeven has moved the website into the `site/` directory, WordPress actually tries to read from `wp-app/site/wp-config.php` rather than `wp-app/wp-config.php`, so, in OpenDRR/h7-riskprofiler, I have changed `site/wp-config.php` to a symlink pointing to `../wp-config.php` to take advantage of the random keys/salts in the generated wp-app/wp-config.php file.

## How to sanitize db-backup/wp_habitatseven_riskprofiler.sql?

For security and privacy reasons:

* In the `wp_users` table, change the `'$P$Bxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'` password hash to an empty string (`''`)
* Replace all real email addresses with `admin@example.com`

## How to log into phpMyAdmin?

* TL;DR: <http://localhost:8080/>, `root`, `password`

While phpMyAdmin shouldn’t be needed for our final workflow, it is definitely handy to have around for debugging.

* Username: `root` (superuser account)
* Password: Same as `MYSQL_ROOT_PASSWORD`, which is `DB_ROOT_PASSWORD` in .env because our docker-compose.yml says so.

See the "Credentials" and "Environment variables summary" sections on <https://hub.docker.com/_/phpmyadmin> for more information.

## env_FILE mentioned in wp-config-docker.php?

Yes, putting something like wp-app/WORDPRESS_DB_HOST_FILE.txt with the content `db` inside, then adding `#WORDPRESS_DB_HOST_FILE=WORDPRESS_DB_HOST_FILE.txt` to `.env`, and setting `environment` in docker-docker.yml accordingly does work.

We probably won't need it, but in case we do:

* [how do you manage secret values with docker-compose v3.1? - Stack Overflow](https://stackoverflow.com/questions/42139605/how-do-you-manage-secret-values-with-docker-compose-v3-1)

## How to edit Simply Static settings with WP-CLI

It seems easiest to use `wp option` (see <https://developer.wordpress.org/cli/commands/option/>) instead of trying to mess with the `mysql` command:

```
$ wp option get simply-static
array (
  'destination_scheme' => '',
  'destination_host' => '.',
  'temp_files_dir' => '/Users/phil/Sites/habitatseven/riskprofiler/site/assets/plugins/simply-static/static-files/',
  'additional_urls' => '',
  'additional_files' => '',
  'urls_to_exclude' => 
  array (
    'http://riskprofiler.demo/site/wp-json' => 
    array (
      'url' => 'http://riskprofiler.demo/site/wp-json',
      'do_not_save' => '1',
      'do_not_follow' => '1',
    ),
    'http://riskprofiler.demo/site/wp-login.php' => 
    array (
      'url' => 'http://riskprofiler.demo/site/wp-login.php',
      'do_not_save' => '1',
      'do_not_follow' => '1',
    ),
  ),
  'delivery_method' => 'zip',
  'local_dir' => '',
  'relative_path' => '',
  'destination_url_type' => 'offline',
...
```

Desired settings:

```
  'temp_files_dir' => '/var/www/html/site/assets/plugins/simply-static/static-files/',
  ...
  'delivery_method' => 'local',
  'local_dir' => '/var/www/html_static/',
  'destination_url_type' => 'offline',
```

To update these _nested values_ in the `simply-static` option, we use the [`wp option patch`](https://developer.wordpress.org/cli/commands/option/patch/) commands:

```
wp option patch update simply-static 'temp_files_dir' '/var/www/html/site/assets/plugins/simply-static/static-files/'
wp option patch update simply-static 'delivery_method' 'local'
wp option patch update simply-static 'local_dir' '/var/www/html_static/'
wp option patch update simply-static 'destination_url_type' 'offline'
```

(the quotation marks aren't needed, but they make it easier to read with my feeble eyes. 😄)

## How to run Simply Static

1. Choose **Save for offline use** (Convert all URLs for your WordPress site so that you can browse the site locally on your own computer without hosting it on a web server.)
    * Rationale: https://beta.riskprofiler.ca/ is served from AWS S3, and the most straightforward and safest way for the URLs to work is to link them to index.html instead of to the directory (which S3 denies access by default).

(to be continued...)

## Directories and IP address errors (Simply Static in Docker)

![image](https://user-images.githubusercontent.com/1274764/164523147-90be6542-383f-482b-a7d3-a958e74012bd.png)

### Unable to write to local_dir and temp_files_dir

TODO:

* Fix this heading
* Document the changes to docker-compose.yml, and how the directories need to be created on the host and `chmod www-data:www-data` before hand.

### Checking if WordPress can make requests to itself from `172.27.0.4`: Not a valid url

Run `docker exec -it riskprofiler-cms_wordpress_1 /bin/bash`, and append the following line to /etc/hosts
```
172.27.0.4    riskprofiler.demo
```

TODO: Automate it

## Using WP-CLI to run Simply Static with WP-Cron

Does it work?

```
wp cron event list
```

wp_archive_creation_job_cron

## Docker Compose

### `command`

* https://docs.docker.com/compose/compose-file/compose-file-v3/#command
* See also https://docs.docker.com/engine/reference/builder/#cmd

### `healthcheck`

* https://docs.docker.com/compose/compose-file/compose-file-v3/#healthcheck
* https://docs.docker.com/engine/reference/builder/#healthcheck

Q: If a container ever becomes `unhealthy`, does it become `healthy` again?

> Docker can’t be sure that taking action to fix the unhealthy container won’t make the situation worse, so it broadcasts that the container is unhealthy but leaves it running. The health check continues too, so if the failure is temporary and the next check passes, the container status flips to healthy again.
(Chapter 8 "Supporting reliability with health checks and dependency checks", _Learn Docker in a Month of Lunches_ by Elton Stoneman, <https://livebook.manning.com/concept/docker/health-check>)

Notes:
* Must set version to 3.9