## Package
To install this package you will need:

- PHP 5.3.2+
- Memcached or Redis

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "rlacerda83/lumen-elocache": "@dev"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require rlacerda83/lumen-elocache:@dev
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.
> You may need to set your `minimum-stability` to `dev`.

## Drivers

1. See [this link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-memcache-on-ubuntu-14-04) to install memcached.
2. See [this link](http://linuxg.net/how-to-install-redis-server-3-0-0-on-ubuntu-14-10-ubuntu-14-04-ubuntu-12-04-and-derivative-systems/) to install redis.

If you are using Redis, you must add these dependencies in your composer.

```json
"require": {
        "predis/predis": "~1.0",
        "illuminate/redis": "5.0.*",
```

[Usage →](https://github.com/rlacerda83/lumem-elocache/wiki/Usage)
