# Intercept

[![Latest Stable Version](https://poser.pugx.org/midnite81/intercept/version)](https://packagist.org/packages/midnite81/intercept) [![Total Downloads](https://poser.pugx.org/midnite81/intercept/downloads)](https://packagist.org/packages/midnite81/intercept) [![Licence](https://poser.pugx.org/midnite81/intercept/license.svg)](https://packagist.org/packages/midnite81/intercept)

Laravel middleware for IP restrictions, cache control and Facebook link previews.

## Installation

Version 2 requires PHP 8.2 or later in the 8.x series and Laravel 12.77 or later in the 12.x series.

```bash
composer require "midnite81/intercept:^2.0"
```

Add the provider to the existing array in `bootstrap/providers.php`. Intercept does not register it automatically.

```php
return [
    App\Providers\AppServiceProvider::class,
    Midnite81\Intercept\InterceptServiceProvider::class,
];
```

Publish the [configuration](config/intercept.php) to `config/intercept.php`.

```bash
php artisan vendor:publish --provider="Midnite81\Intercept\InterceptServiceProvider"
```

## Apply middleware to a route

Pass the middleware class directly to the route. For example, to prevent browsers from caching a report page, add the following to `routes/web.php` in an application with a `report` view.

```php
use Illuminate\Support\Facades\Route;
use Midnite81\Intercept\Middleware\NoCache;

Route::view('/report', 'report')->middleware(NoCache::class);
```

All four classes below live in `Midnite81\Intercept\Middleware`.

| Middleware | Behaviour |
| --- | --- |
| `NoCache` | Adds cache control and pragma headers to the response. |
| `NoFacebook` | Returns a short message when the user agent contains `facebookexternalhit`. |
| `IsLocal` | Checks `local_ips` and renders the view named by `not-local` on a mismatch. |
| `RestrictHomeIp` | Checks `authorised_ips` and renders the view named by `not-ip-authorised` on a mismatch. |

Both IP lists default to `192.168.*.*`. Set each list for your network and provide the rejection views before enabling IP checks. The default view names are `errors.not-local` and `errors.no-ip`.

## Upgrading from 1.x

Version 2 drops Laravel 5–7 support. Keep any custom settings from your published configuration. If your routes use old middleware aliases, replace them with the class names above or register the aliases in your application's middleware configuration.
