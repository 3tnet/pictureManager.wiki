安装此扩展需要以下依赖
* laravel 5.1+

在命令行运行 `composer require`。

在 `config/app.php` 中注册服务提供者到 `providers` 数组：
```
'providers' => [
    // ...
    Ty666\PictureManager\PictureManagerServiceProvider::class
]
```
发布配置文件：
`php artisan vendor:publish --provider="Dingo\Api\Provider\LaravelServiceProvider"`

## Facades
### `Ty666\PictureManager\Facades\PictureManager`