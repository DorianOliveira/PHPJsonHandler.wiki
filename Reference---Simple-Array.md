## JsonHandler :: CreateFromArray()

*params*: $array, $key

Create the JSON from a simple array.*

*params details*
* **array**: The array
* **key**: Main key from JSON
  * *default value*: 'result'

*returns*: Nothing

*Sample code*
```php
$array = array('Chips', 'Potato', 'Apple', 'Bacon');

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromArray($array);
$jsonHandler -> PrintJson();
```