# Providers

You can extends or replace some funcionality of Hope using the Dependency Injection system. Just two steps and every thing is running.

1) Create your own Provider.

```php
<?php
namespace App\Providers;

class MyRequestProvider implements Hope\Contracts\ProviderInterface
{
    public static function register(Hope\Application $app)
    {
        $app->bind('Hope\Http\Request', function() {
            return new App\Http\MyRequest();
        });
    }
}
```

2) Add it with the method `addExternalProviders`.

```php
$app->addExternalProviders([
    App\Providers\YourProviderClassProvider::class,
]);

```

CAUTION: This method must stay before `bootstrap()`.