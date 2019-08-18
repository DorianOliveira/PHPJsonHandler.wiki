*params:$key, $value, $item_key = '')*

Set the *$value* in the *$key* index in the array data from JsonHandler.

****
*params details*
* **key**: The index key. If the key exists in the object JSON, it will be replaced. if not, will be created.
* **value**: The value to assign to index.
* **item_key**: The array index item to set value.

*returns*: Nothing

*Sample code*
```php

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($arrayObject);

//Create a new key 'newName' with the value 'Paul' in the first object (0 index).
$jsonHandler -> AddItem('newName', 'Paul', 0);

//Creating custom values from itens in array
$arrayData = $jsonHandler -> GetArray();

//Getting the data in the 'result' key. In this case, 'Result' is the main key from JSON.
$arrayDataResult = $arrayData['result'];

//Foreaching the data, with a key / value loop.
foreach($arrayDataResult as $itemKey => $itemValue)
{
    //Checking if the KEY 'id' is set.
    if(isset($itemValue['id']))
    {
        //Create a new base64 value from the id
        $base64 = base64_encode($itemValue['id']);
        //Add a item called 'base64' in the $itemKey item.
        $jsonHandler -> AddItem('base64', $base64, $itemKey);
    }
}
```