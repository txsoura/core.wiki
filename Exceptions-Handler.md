## Exceptions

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