# PHP Json Handler - Object List

## Basic Usage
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

//Adding the objects into array
$ListObjects[] = $a1;
$ListObjects[] = $a2;

//Creating JSON from list.
$jsonHandler = new JsonHandler();
$jsonHandler -> CreateFromListObject($ListObjects);
$jsonHandler -> PrintJson();

//If i correctly copy and paste the code from my tests, the result will be:

{"result":[{"id":"1","name":"Paul","birthday":"03\/01\/1991","description":"Test description"},{"id":"2","name":"Aaron Paul","birthday":"03\/01\/1901","description":"Teste description 2"},{"gender":"Male","schooling":null,"birthday":"2\/1\/1980","description":null,"id":3,"name":"Valerya"}],"length":3}
```
