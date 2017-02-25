基本用法

```
include 'SQLBuilder/Autoloader.php';

$builder    = Candy\bundle\SQLBuilder\Autoloader::Register();
$condition  = array(
    'slug'   => ':slug', 
    'type'   => ':type', 
    'status' => ':status'
);

$sql  = $builder->from('table_name')
                ->where($condition)
                ->order_by(':order')
                ->limit(':limit', ':offset')
                ->get();
var_dump($sql);
```

`SELECT * FROM table_name WHERE AND table_name.slug = :slug AND table_name.type = :type AND table_name.`status` = :status ORDER BY :order LIMIT :offset, :limit`