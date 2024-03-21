> The exceptions handler is only available to laravel 7+ and 9- versions

## Handler class

Bellow the example, of how your Exception handler needs to look like:
```php
<?php

namespace App\Exceptions;

use Txsoura\Core\Exceptions\CoreHandler;
use Throwable;

class Handler extends CoreHandler
{
    /**
     * Register the exception handling callbacks for the application.
     */
    public function register(): void
    {
        $this->reportable(function ($request, Throwable $e) {
           // ...
        });
    }
}

```

### Exceptions

The error messages will come in the language based on the locale from translations, in which only `en`, `pt`, and `es` are available.
All exceptions below have been treated by core, you should only extend `CoreHandler` on `Handler.class` as shown in the previous example.
- `ModelNotFoundException`;
- `RelationNotFoundException`;
- `InvalidSignatureException`;
- `MethodNotAllowedHttpException`;
- `NotFoundHttpException`;
- `ThrottleRequestsException`;
- `AccessDeniedHttpException`;
- `UnauthorizedHttpException`;
- `RouteNotFoundException`.
