#PHP Json Handler Reference

## METHODS

### JsonHandler :: CreateFromArray($array, $key = 'result')
*@param array* - The array

*@param key* - The root key from JSON
*returns* NULL

Create the JSON from a simple array.

*Sample code*
```php
$array = array('Chips', 'Potato', 'Apple', 'Bacon');

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromArray($array);
$jsonHandler -> PrintJson();
```

### JsonHandler :: CreateFromObject($obj, $fields=array(), $key = 'result', $optionsMethods = array(), $includeObjectVars = false)
*@param obj* - The object

*@param fields* - The list of fields to add in the final JSON. *If empty, all properties will be used*

*@param key* - The main key from JSON

**@param optionsMethods - Not working yet. **

*@param includeObjectVars* - If true, the object vars (object keys dynamically created) will be added in the JSON too.

Create the JSON from a single object.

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

### JsonHandler :: CreateFromListObject($obj, $fields=array(), $key = 'result', $optionsMethods = array(), $includeObjectVars = false)
*@param obj* - The object

*@param fields* - The list of fields to add in the final JSON. *If empty, all properties will be used*
Default value: array()

*@param key* - The main key from JSON.
Default value = 'result'

**@param optionsMethods - Not working yet. **
Default value = array()

*@param includeObjectVars* - If true, the object vars (object keys dynamically created) will be added in the JSON too.
Default value = false

Create the JSON from a object list.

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

//Adding the objects into array
$ListObjects[] = $a1;
$ListObjects[] = $a2;

//Creating JSON from list.
$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($ListObjects);
$jsonHandler -> PrintJson();
```


