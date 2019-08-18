## JsonHandler :: CreateFromListObject()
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

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromObject($a1);
$jsonHandler -> PrintJson();
```