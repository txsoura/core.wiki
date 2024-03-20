Welcome to the core wiki!

> Core provides a simple repository pattern CRUD features for Rest API's

1. [Installation](https://github.com/txsoura/core/wiki/Installation)
2. [Usage](https://github.com/txsoura/core/wiki/Usage) 
4. [Query params filters](https://github.com/txsoura/core/wiki/Query-Params)

## Compatibility
Use the correct version that corresponds to your Laravel installation as seen below:
| Laravel version          | Core version     |
| :-------------- | :------- | 
| `7.*` | `7.*` | 
| `8.*` | `7.*` | 


## Translation

The default language is the same one you defined in your app, and has available `['en','pt','es']`. To change the language, you must request with a `Locale` header.

*P.S:* This feature, allows you to change the entire app language.

```http
GET /api/v1/addresses
```

| Header   | Type     | Value | Description                                                 |
| :------- | :------- | :---- | :---------------------------------------------------------- |
| `Locale` | `string` | pt    | This an option feature, you must provide `en`, `es`, or `pt` |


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
