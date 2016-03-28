[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

The global session singleton (`Geko_App_Session`) can be accessed via `$this->regGet()` in Layout or Service class context, or `Geko_App::get()` in all other circumstances using the `sess` key.

It's fairly simple to use. Use the `set()` method to set a value, and use the `get*()` method to retrieve a value.

```php
<?php

$oSess = $this->regGet( 'sess' );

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

