to support laravel's facade, you should create custom autoload file `.autoload.php`, and put contents

```php
<?php
// for composer autoload
require __DIR__.'/vendor/autoload.php';

$facade_alias = [
    'App'          => \Illuminate\Foundation\Application::class,
    'Artisan'      => \Illuminate\Contracts\Console\Kernel::class,
    'Auth'         => \Illuminate\Auth\AuthManager::class,
    'Blade'        => \Illuminate\View\Compilers\BladeCompiler::class,
    'Bus'          => \Illuminate\Contracts\Bus\Dispatcher::class,
    'Cache'        => \Illuminate\Cache\Repository::class,
    'Config'       => \Illuminate\Config\Repository::class,
    'Cookie'       => \Illuminate\Cookie\CookieJar::class,
    'Crypt'        => \Illuminate\Encryption\Encrypter::class,
    'DB'           => \Illuminate\Database\Capsule\Manager::class,
    'Event'        => \Illuminate\Events\Dispatcher::class,
    'File'         => \Illuminate\Filesystem\Filesystem::class,
    'Gate'         => \Illuminate\Contracts\Auth\Access\Gate::class,
    'Hash'         => \Illuminate\Contracts\Hashing\Hasher::class,
    'Lang'         => \Illuminate\Translation\Translator::class,
    'Log'          => \Illuminate\Log\Writer::class,
    'Mail'         => \Illuminate\Mail\Mailer::class,
    'Notification' => \Illuminate\Notifications\ChannelManager::class,
    'Password'     => \Illuminate\Auth\Passwords\PasswordBrokerManager::class,
    'Queue'        => \Illuminate\Queue\Capsule\Manager::class,
    'Redirect'     => \Illuminate\Routing\Redirector::class,
    'Redis'        => \Illuminate\Redis\RedisManager::class,
    'Request'      => \Illuminate\Http\Request::class,
    'Response'     => \Illuminate\Contracts\Routing\ResponseFactory::class,
    'Route'        => \Illuminate\Routing\Router::class,
    'Schema'       => \Illuminate\Database\Schema\Blueprint::class,
    'Session'      => \Illuminate\Session\Store::class,
    'Storage'      => \Illuminate\Contracts\Filesystem\Factory::class,
    'URL'          => \Illuminate\Routing\UrlGenerator::class,
    'Validator'    => \Illuminate\Validation\Factory::class,
    'View'         => \Illuminate\View\View::class,
];

// for facade alias
foreach ($facade_alias as $facade => $original_class) {
    if (!class_exists($facade)) {
        class_alias($original_class, $facade);
    }
}
```
and then create `.phpcd.vim`, and put contents
```VimL
" use a custom autoload file instead of composer's vendor/autoload.php
let g:phpcd_autoload_path = '.autoload.php'
let g:phpcd_disable_static_filter = 1
```

---
If you do all thing above, you will find some facade like `View` still has nothing to complete. But why?

As we type `View::`, phpcd.vim will fetch all static methods and properties and push into complete menu. 
However, the original class of `View` is `\Illuminate\View\View::class`, which does no have any static
method and property. So you get nothing.

But why it works in Laravel? It is because laravel's facade will automatically create a instance for `View`.
However, this is impossible for phpcd.vim.

All in all, by this approach, we can only support Facades' real static method.