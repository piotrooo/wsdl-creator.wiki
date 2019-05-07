### Annotations

- `@desc` method documentation description
- `@param` object $name @string=$note @int=$age
- `@param` object $name @string[]=$notes @int=$age
- `@param` object[] $names @string=$note @int=$age
- `@param` object[] $names @string[]=$notes @int=$age
- `@param` object $name @(wrapper $wrapp @className=\Namespace\To\ClassName) @int=$id
- `@param` object $name @(wrapper[] $wrappers @className=\Namespace\To\ClassName) @int=$id
- `@param` object[] $names @(wrapper $wrapp @className=\Namespace\To\ClassName) @int=$id
- `@param` object[] $name @(wrapper[] $wrappers @className=\Namespace\To\ClassName) @int=$id
- `@return`

### Class User

```php
class User
{
    /**
     * @type int
     */
    public $id;
    /**
     * @type string
     */
    public $name;
    /**
     * @type int
     */
    public $age;
}
```

### Usage 1

```php
/**
* @param object $name @string=$note @int=$age
*/
public function method($name)
```

This method accept input object with **note** (string) and **age** (int) fields.

### Usage 2

```php
/**
* @param object $name @string[]=$notes @int=$age
*/
public function method($name)
```

In this example is similar to the above, but in **notes** field you can pass array of strings.

### Usage 3

```php
/**
* @param object[] $names @string=$note @int=$age
*/
public function method($names)
```

This example input parameter in an array of objects, which can be represent by:

```php
$obj1 = new stdClass();
$obj1->note = 'string';
$obj1->age = 12;
$obj2 = new stdClass();
$obj2->note = 'string';
$obj2->age = 12;

$names[] = $obj1;
$names[] = $obj2;
```

### Usage 4

```php
/**
* @param object[] $names @string[]=$notes @int=$age
*/
public function method($names)
```

Array of objects contains array of simple type - **notes**.

### Usage 5

```php
/**
* @param object $name @(wrapper $wrapp @className=\Namespace\To\ClassName) @int=$id
*/
public function method($name)
```

Inside the object you can define wrapper to class and append other in-the-fly created field (**id**).

### Usage 6

```php
/**
* @param object $name @(wrapper[] $wrappers @className=\Namespace\To\ClassName) @int=$id
*/
public function method($name)
```

This example is almost identically as above, but in this case you define array of wrappers.

### Usage 7

```php
/**
* @param object[] $names @(wrapper $wrapp @className=\Namespace\To\ClassName) @int=$id
*/
public function method($names)
```

Array of object with wrapper set as field inside the object.

### Example

[ObjectTypeExample](https://github.com/piotrooo/wsdl-creator/blob/master/examples/ObjectExampleSoapServer.php)