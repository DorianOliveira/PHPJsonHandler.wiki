*params: $list_item, $fields, $key, $optionsMethods, $includeObjectVars*

Create the JSON from a single object.

*params details*
* **list_item**: The object list to convert into JSON
* **fields**: The list of fields to add in the final JSON. *If empty, all properties will be used*
  * *default value*: empty array

* **key**: The main key from JSON
  * *default value*: 'result'
* **optionsMethods**: NOT WORKING
  * default value*: empty array
* **includeObjectVars** - If true, the object vars (object keys dynamically created) will be added in the JSON too.
  * default value*: false

*returns*: Nothing



```php

//Sample object
$a1 = new A();
$a1 -> setId('1');
$a1 -> setName('Paul');
$a1 -> birthday = '03/01/1991';
$a1 -> description = 'Test description';

$a2 = new A();
$a2 -> setId('2');
$a2 -> setName('Aaron Paul');
$a2 -> birthday = '03/01/1901';
$a2 -> description = 'Teste description 2';

$ListObjects[] = $a1;
$ListObjects[] = $a2;

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($ListObjects);
$jsonHandler -> PrintJson();
```