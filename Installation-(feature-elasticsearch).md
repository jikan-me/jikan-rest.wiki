⚠ DO NOT use this guide. This is for the [feature/elasticsearch](https://github.com/jikan-me/jikan-rest/tree/feature/elasticsearch) branch only which is currently under development.

***

# 🐳 Docker Installation
Not available.

# Manual Installation

ℹ _This installation guide is for Jikan REST API v4 only._

- [PHP 8.0](https://linuxize.com/post/how-to-install-php-8-on-ubuntu-20-04/)
- [Composer 2](https://getcomposer.org/download/)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [MongoDB](https://docs.mongodb.com/manual/installation/)*
  - _Does not require a self-managed installation, you can connect to a cloud-managed MongoDB instance as well_
- [Elasticsearch](https://www.elastic.co/elasticsearch/)*
  - _Does not require a self-managed installation, you can connect to a cloud-managed Elasticsearch instance as well_

- [Apache](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04) (optional)


✅ Tested with Ubuntu 20

***

# Getting Started

## Prerequisites

1. Install [Git](https://git-scm.com/) and build-essentials for compiling the PHP MongoDB Driver
    - `sudo apt install git build-essential`
2. Install [PHP 8.0](https://linuxize.com/post/how-to-install-php-8-on-ubuntu-20-04/)
3. Install Required PHP 8.0 dependencies
    - `sudo apt install php8.0-{xml,mbstring,common,curl,pear}`
    - Note: `pear` will install [PECL](https://pecl.php.net/) for you
4. Install PHP MongoDB Driver
    - `sudo pecl install mongodb`
    - Add `extension=mongodb.so` to your `php.ini` (On Ubuntu 20 it will be in `/etc/php/8.0/`)


## Installing Jikan REST API v4
1. Clone the repo in `/var/www`
    - `git clone https://github.com/jikan-me/jikan-rest.git`
    - Jikan REST API v4 will now be in `/var/www/jikan-rest`
    - Change Directory: `cd jikan-rest`
2. If you haven't installed [Composer 2](https://getcomposer.org/download/) yet, now's the time
3. Make sure you have appropriate write permissions for `/var/www/jikan-rest`
4. Install Jikan REST API v4 dependencies
    - `composer install` (If you have Composer installed [Globally](https://getcomposer.org/doc/00-intro.md#globally).
    - `php path/to/composer.phar install`
5. Copy Environment variables
   - `cp .env.dist .env` ([Read: Configuring your Jikan REST API v4 Instance](https://github.com/jikan-me/jikan-rest/wiki/Configuration))
6. Run Database Migrations with `php artisan migrate`
7. Enable the scheduler by adding it to `corntab -e`
   - `* * * * * cd /var/www/jikan-rest && php artisan schedule:run >> /dev/null 2>&1`
   - You can modify the scheduler [here](https://github.com/jikan-me/jikan-rest/blob/master/app/Console/Kernel.php#L46)

## Ignition

### For Development
- For Development purposes, you can use PHP's own built-in webserver
   - Run the following in `/var/www/jikan-rest`: `php artisan serve` ([Read: Artisan Commands](https://github.com/jikan-me/jikan-rest/blob/master/COMMANDS.MD))

### Apache

You can use Apache to host the Jikan REST API (it's what I use personally too)

1. `sudo apt install apache2`
2. Set `AllowOverride All` in `/etc/apache2/apache2.conf` inside `<Directory /var/www/>`
3. Edit your virtual host document root
    - By default it's in `/etc/apache2/sites-available/000-default.conf`: `DocumentRoot /var/www/jikan-rest/public`
    - If you have other sites, you can set up a different virtual host ([Learn More](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04))
4. Enable Mod Rewrite and Mod Deflate (for GZIP'd responses)
    - `sudo a2enmod deflate && sudo a2enmod rewrite`
5. Restart the Apache server
    - `sudo service apache2 restart`

Your very own Jikan REST API v4 is now good to go!
    - Tune into `http://localhost/v4` to access the API

### Nginx/Other Web Servers
- ℹ️ If you wish to configure it for Nginx or anything else, you'll have to port the rewrite rules located at `public/.htaccess`


## Configuration
https://github.com/jikan-me/jikan-rest/wiki/Configuration

## Using Elasticsearch
https://github.com/jikan-me/jikan-rest/wiki/Set-Up-Elasticsearch-with-MongoDB-(feature-elasticsearch)

***

## Troubleshooting
Please read the [troubleshooting guide](https://github.com/jikan-me/jikan-rest/blob/master/TROUBLESHOOTING.md).
For any additional help, join our [Discord server](http://discord.jikan.moe/).

## Artisan Commands
Please read the [commands guide](https://github.com/jikan-me/jikan-rest/blob/master/COMMANDS.MD).
For any additional help, join our [Discord server](http://discord.jikan.moe/).

## Information
If you don't want to host your instance, there's a public API available.

- **[REST DOCUMENTATION](https://docs.api.jikan.moe/)**
- **[Apps/Projects using JikanREST](https://jikan.moe/showcase)**

## Wrappers

See the list of wrappers [here](https://github.com/jikan-me/jikan-rest/blob/master/README.MD#wrappers)