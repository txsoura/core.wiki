## Installation

To install this package you will need:
- Laravel 7 + (see compatibility table)
- PHP 7.2 +

You can install the package via composer:

```bash
composer require txsoura/core
```

Once this installation has finished, you will need to add the service provider to the `providers` array in your app.php config as follows:
```php
Txsoura\Core\Providers\CoreServiceProvider
```