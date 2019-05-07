### Annotations

- `@desc` method documentation description
- `@param` type **$variable_name**
- `@return` type **$return**

For all of the `types` please visit [this site](http://infohost.nmt.edu/tcc/help/pubs/rnc/xsd.html#xsd-types).

### Usage 1

```php
/**
* @param string $name
*/
public function method($name)
```

This type of the annotation - `@param` - allows to the create simple input parameter type `string` for the variable - `$name`.

### Usage 2

You can also use the `arrays` of the simple types.

```php
/**
* @param string[] $names
*/
public function method($names)
```

In the input parameter now is defined array of the `strings`.

### Example

[SimpleTypeExample](https://github.com/piotrooo/wsdl-creator/blob/master/examples/SimpleExampleSoapServer.php)