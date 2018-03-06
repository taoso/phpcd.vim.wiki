First install the [barryvdh/laravel-ide-helper](https://github.com/barryvdh/laravel-ide-helper) and generate the **_ide_helper.php** file.

Then create `.autoload.php`, and put contents
```php
<?php
require './vendor/autoload.php';
require './_ide_helper.php';
```

And finally create `.phpcd.vim`, and put contents
```VimL
let g:phpcd_autoload_path = '.autoload.php'
```