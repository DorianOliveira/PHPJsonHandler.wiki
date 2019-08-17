# PHP Json Handler

## How to Use

```php
require_once 'your-folder/JsonHandler.php';
use JsonHandler\JsonHandler;
```
## Creating JSON from a object list

```php

/*Sample Class*/

class A
{
	private $id;
	private $name;
	public $birthday;
	public $description;

	public function getId(){
		return $this->id;
	}

	public function setId($id){
		$this->id = $id;
	}

	public function getName(){
		return $this->name;
	}

	public function setName($name){
		$this->name = $name;
	}
}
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

$b1 = new B();

$b1 -> setId(3);
$b1 -> setName('Valerya');
$b1 -> birthday = '2/1/1980';


$ListObjects[] = $a1;
$ListObjects[] = $a2;

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($ListObjects);
$jsonHandler -> PrintJson();
```

## Creating JSON from a single object
```php
$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromObject($a1);
$jsonHandler -> PrintJson();
```

## Creating JSON from a single Array

```php

$array = array('Chips', 'Potato', 'Apple', 'Bacon');

$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromArray($array);
$jsonHandler -> PrintJson();
```
