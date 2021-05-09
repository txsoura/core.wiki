> Let's suppose that you want to create an `user` CRUD 

## Model example

```typescript
interface User{
   id: number;
   name: string; 
   profile: Profile;
}
```

```typescript
interface Profile{
   id: number;
   birthdate: date; 
}
```
As this library use repository pattern, to create a CRUD we should have the follow folder structure:
```bash
app
|--Http
|   |--Controllers
|   |   |--UserController
|   |
|   |--Requests
|   |   |--UserStoreRequest
|   |   |--UserUpdateRequest
|   |
|   |--Resources
|   |   |--UserResource
|   
|--Models
|   |--User
|   |--Profile
|
|--Respositories
|   |--UserRespository
|   
|--Services
    |--UserService

```