[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

The global session singleton (`Geko_App_Session`) can be accessed via `$this->regGet()` in Layout or Service class context, or `Geko_App::get()` in all other circumstances using the `sess` key.

It's fairly simple to use. Use the `set()` method to set a value, and use the `get*()` method to retrieve a value.

## Obtaining the Global Session Instance

```php
<?php
...

// in a Layout or Service Class
$oSess = $this->regGet( 'sess' );

// anywhere else
$oSess = Geko_App::get( 'sess' );

...
```

## Set a Session Value

```php
<?php
...

$oSess->set( 'simple', 'Simple Value' );
$oSess->set( 'array', array( 1, 2, 3 ) );

$oObj = new StdClass;
$oObj->foo = 'bar';

$oSess->set( 'obj', $oObj );

// fluent interface works

$oSess
	->set( 'foo', ... )
	->set( 'bar', ... )
	->set( 'baz', ... )
;

```

> **Tip:** Limit setting values such as scalars, arrays, and simple objects. Serialization is ultimately handled by [`Zend_Json::encode()`](http://framework.zend.com/manual/1.12/en/zend.json.basics.html) an may not be suitable for complex full blown object instances.

## Get a Session Value

```php
<?php
...

$sSimple = $oSess->get( 'simple' );
$aArray = $oSess->get( 'array' );
$oObj = $oSess->get( 'obj' );

...
```