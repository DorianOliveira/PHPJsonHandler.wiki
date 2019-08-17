# PHP Json Handler

## How it Works

The JSON Handler allows you to create json objects in the server-side in a easy way.

1. It works with **private** and **public** properties.
2. It works with **inherit classess**
3. Allows you to customize **which fields** do you want to use!


## How to Use

```php
require_once 'your-folder/JsonHandler.php';
use JsonHandler\JsonHandler;

//Your code

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($yourObjectArray);
$jsonHandler -> PrintJson();
```
Take a look in the complete reference!