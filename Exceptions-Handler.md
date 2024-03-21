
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

All exceptions below have been treated by core, you should only extend `CoreHandler` in the exception handler to solve:
- `ModelNotFoundException`;
- `RelationNotFoundException`;
- `InvalidSignatureException`;
- `MethodNotAllowedHttpException`;
- `NotFoundHttpException`;
- `ThrottleRequestsException`;
- `AccessDeniedHttpException`;
- `UnauthorizedHttpException`;
- `RouteNotFoundException`.
