### Configuration
In your .env file, set the cache driver for **memcached** or **redis**.

`CACHE_DRIVER=memcached`

### Repositories
This package uses repositories paterns. To access the cache service it must create a class and extend the AbstractRepository.

Let's see the following example:

```php
namespace App\Repositories\Eloquent;

use Elocache\Repositories\Eloquent\AbstractRepository;
use Illuminate\Http\Request;
use QueryParser\ParserRequest;

// extend abstractRepository
class EmailRepository extends AbstractRepository
{
    // enable\disable cache for this class - Default is true
    protected $enableCaching = true;

    // enable\disable log for this class - Default is true
    protected $enableLogging = true;
    
    // Cache duration in minutes - Default is 0
    protected $cacheForMinutes = 0;

    // you need to declare this function
    /**
     * Specify Model class name.
     *
     * @return mixed
     */
    public function model()
    {
        return 'App\Models\Email';
    }

    // this is a custom function using the cache service
    // To handle paginate cache, use this example
    public function findAllPaginate(Request $request, $itemsPage = 30)
    {
        $key = md5($itemsPage.$request->getRequestUri());
        $queryParser = new ParserRequest($request, $this->getModel());
        $queryBuilder = $queryParser->parser();

        return $this->cacheQueryBuilder($key, $queryBuilder, 'paginate', $itemsPage);
    }
    
    // function without cache
    public function findAwaysWithoutCache()
    {
        return $this->getModel()->all();
    }

    // your other functions
}
```

The AbstractRepository has the following methods:
- `create(array $data)`
- `update(array $data, $id, $attribute="id")`
- `delete($id)`
- `find($id, $columns = array('*'))` - **cached**
- `findBy($attribute, $value, $columns = array('*'))` - **cached**
- `all($columns = array('*'))` - **cached**

### Clearing cache automatically
To clear the cache automatically you need to add the BaseObserver in your model.

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Elocache\Observers\BaseObserver;

class Email extends Model
{
    // just add this in your models and the cache will be automatically cleared
    public static function boot()
    {
        parent::boot();
        Self::observe(new BaseObserver);
    }
}
```
### Using in controllers
It is very simple, use the dependencies injector.

```php
namespace App\Http\Controllers;

use App\Models\Email;
use Illuminate\Http\Request;
use Laravel\Lumen\Routing\Controller as BaseController;
use App\Repositories\Eloquent\EmailRepository;

class EmailController extends BaseController
{

    /**
     * @var EmailRepository
     */
    private $repository;

    /**
     * @param EmailRepository $repository
     */
    public function __construct(EmailRepository $repository)
    {
        $this->repository = $repository;
    }

    /**
     * @return \Symfony\Component\HttpFoundation\Response
     */
    public function index(Request $request)
    {
        return response()->json($this->repository->findAllPaginate($request, 5));
    }

    /**
     * @param $id
     * @return \Symfony\Component\HttpFoundation\Response
     */
    public function get($id)
    {
        $email = $this->repository->find($id);
        if (! $email) {
            throw new StoreResourceFailedException('Email not found');
        }

        return response()->json($email);
    }
```

[← Installation](https://github.com/rlacerda83/lumem-elocache/wiki/Installation)