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
```

---
