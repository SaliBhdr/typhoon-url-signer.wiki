## Installation

#### Install with Composer
```sh
 $ composer require salibhdr/typhoon-url-signer
```
#### Laravel

Register the `UrlSignerServiceProvider`
in your config/app.php configuration file:

---

```php
'providers' => [

     // Other service providers...
     
     SaliBhdr\UrlSigner\Laravel\ServiceProviders\UrlSignerServiceProvider::class,
],
```
Run `vendor:publish` command:

```sh
php artisan vendor:publish --provider="SaliBhdr\UrlSigner\Laravel\ServiceProviders\UrlSignerServiceProvider"
```
It will generate the `urlSigner.php` under config directory.

Copy `URL_SIGN_KEY` to your env:

```sh

URL_SIGN_KEY=

```
Run the `urlSigner:generate` command to generate a signKey:

```sh
php artisan urlSigner:generate
```
It will generate the a sign key in `.env` file.

#### Lumen

----

Register The the `UrlSignerServiceProvider` In bootstrap/app.php:

```php
$app->register(SaliBhdr\UrlSigner\Laravel\ServiceProviders\UrlSignerServiceProvider::class);
```

Copy the package config file to config directory (you may need to create one):

Copy `URL_SIGN_KEY` to your env:

```sh

URL_SIGN_KEY=

```
Run the `urlSigner:generate` command to generate a signKey:

```sh
php artisan urlSigner:generate

```
It will generate a `signKey` in `.env` file.