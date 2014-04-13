###Annotations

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

###Class User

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

###Usage 1

```php
/**
* @param object $name @string=$note @int=$age
*/
public function method($name)
```

This method accept input object with **note** (string) and **age** (int) fields.

###Usage 2

```php
/**
* @param object $name @string[]=$notes @int=$age
*/
public function method($name)
```

In this example is similar to the above, but in **notes** field you can pass array of strings.


###Example

[ObjectTypeExample](https://github.com/piotrooo/wsdl-creator/blob/master/examples/ObjectExampleSoapServer.php)