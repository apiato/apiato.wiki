<a name="Models"></a>
###Models

[WIKI](https://github.com/Mahmoudz/Freestyle-Architecture#Models)

####Code sample:

```php
namespace Mega\Modules\Tag\Models;

use Mega\Services\Core\Model\Abstracts\Model;

class Tag extends Model
{
    protected $table = 'tags';

    protected $fillable = [
        'label',
        'user_id'
    ];

    protected $hidden = [];

    public function user()
    {
        return $this->belongsTo(\Mega\Modules\User\Models\User::class);
    }
}

```
