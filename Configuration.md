To start working with **wsdl-creator** you must create the new `WSDLCreator` object and define for it:

* class to generate `WSDL`
* `SOAP` server location
* document `namespace`

```php
$wsdl = new \WSDL\WSDLCreator('ClassName', 'http://localhost/wsdl-creator/ClassName.php');
$wsdl->setNamespace("http://foo.bar/");
```

`SOAP` server must be created in the location specified in the `WSDLCreator`.

```php
$server = new SoapServer(null, array(
    'uri' => 'http://localhost/wsdl-creator/ClassName.php'
));
$server->setClass('ClassName');
$server->handle();
```

To render the `XML` use method `renderWSDL`. 

For the correct load the generator classes use composer loader which is in the `vendor/autoload.php` location.

Full configuration listing:

```php
require_once 'vendor/autoload.php';

use WSDL\WSDLCreator;

if (isset($_GET['wsdl'])) {
    $wsdl = new WSDLCreator('ClassName', 'http://localhost/wsdl-creator/ClassName.php');
    $wsdl->setNamespace("http://foo.bar/");
    $wsdl->renderWSDL();
    exit;
}

$server = new SoapServer(null, array(
    'uri' => 'http://localhost/wsdl-creator/ClassName.php'
));
$server->setniegoClass('ClassName');
$server->handle();
```

Now if you try to call the address `http://localhost/wsdl-creator/ClassName.php?wsdl` in response you receive the `WSDL` document.