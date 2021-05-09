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

As this library use a repository pattern, to create a CRUD we should have the following folder structure:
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

## Controller example
```php
<?php

namespace App\Http\Controllers;

use App\Http\Resources\UserResource;
use App\Repositories\UserRepository;
use App\Services\UserService;
use Txsoura\Core\Http\Controllers\Traits\CRUDMethodsController;
use Txsoura\Core\Http\Controllers\Traits\SoftDeleteMethodsController;

class Usercontroller extends Controller
{
    use CRUDMethodsController;
    use SoftDeleteMethodsController; //when softDelete

    /**
     * @var UserRepository
     */
    protected $repository;

    /**
     * @var UserResource
     */
    protected $resource = UserResource::class;

    /**
     * @var UserService
     */
    protected $service;

    /**
     * UserController constructor.
     */
    public function __construct(UserService $service, UserRepository $repository)
    {
        $this->service = $service;
        $this->repository = $repository;
    }
}

```

## Request example
```php
<?php

namespace App\Http\Requests;

use Illuminate\Support\Str;
use Txsoura\Core\Http\Requests\CoreRequest;

class UserStoreRequest extends CoreRequest
{
    /**
     * Prepare the data for validation.
     *
     * @return void
     */
    protected function prepareForValidation()
    {
        return $this->replace([
            'name' => ucwords($this->name)
        ]);
    }

    /**
     * Get the validation rules that apply to the request.
     *
     * @return array
     */
    public function rules()
    {
        return [
            'name' => 'required|string'
        ];
    }
}
```