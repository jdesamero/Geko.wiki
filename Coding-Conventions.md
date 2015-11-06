# Variable Names

Variable names should be camel-cased. Name should be prefixed with single letter code indicating type.

* i - Integer
* f - Float
* s - String
* a - Array
* o - Object
* r - Resource (PHP)
* c - Callback
* m - Mixed
* e - jQuery Element (Javascript/jQuery)

PHP

```php
<?php

$iCount = 100;
$fPi = 3.14;
$sValue = 'Foo bar baz';
$aIds = array( 101, 102, 103 );
$oDate = new DateTime( ... );

$cStuff = function( ... ) {
	return ...;
};

...
```

Javascript

```javascript
<script type="text/javascript">

var iCount = 100;
var fPi = 3.14;
var sValue = 'Foo bar baz';
var aIds = [ 101, 102, 103 ];
var oDate = { foo: ..., bar: ... };

var cStuff = function( ... ) {
	return ...;
};

...
```

# Class/Method Names (PHP)

The naming and organization of class files follows that of [Zend Framework](http://framework.zend.com/manual/1.12/en/coding-standard.naming-conventions.html). Classes are then named accordingly. 

Sample File Hierarchy

	library/
		Geko/
			Foo.php
			Bar/
				Baz.php
				SomeThing.php
			Bar.php
		Geko.php

* There should only be one class per file.
* File does not need to end in `?>`. In fact, this should be avoided.

`library/Geko.php`

```php
<?php

class Geko
{
	...
}

```

`library/Geko/Foo.php`

```php
<?php

class Geko_Foo
{
	...
}

```

`library/Geko/Bar/Baz.php`

```php
<?php

class Geko_Bar_Baz
{
	...
}

```

`library/Geko/Bar/SomeThing.php`

```php
<?php

class Geko_Bar_SomeThing
{
	...
}

```




# Function Names

If possible, standalone functions should be avoided. Better to have them as static methods to prevent any naming conflicts, and keeps code more organized.


# Indentation

Use tabs