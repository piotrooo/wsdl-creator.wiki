### Annotations

- `@desc` method documentation description
- `@param` wrapper[] $name **@className=ClassName**
- `@return` wrapper $name **@className=\Namespace\To\ClassName**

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
* @param wrapper $user @className=User
*/
public function method($user)
```

This type of the annotation allows you to passing object (`User`) into method. You create object with all public fields in the wrapped class, which are `@type` annotation.

### Usage 2

```php
/**
* @param wrapper[] $users @className=User
*/
public function method($users)
```

In this example, you can creating array of wrappers.

### Example

[WrapperTypeExample](https://github.com/piotrooo/wsdl-creator/blob/master/examples/WrapperExampleSoapServer.php)