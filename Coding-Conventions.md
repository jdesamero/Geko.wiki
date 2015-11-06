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

# Function Names

(Content to come...)

# Class Names (PHP)

(Content to come...)

# Indentation

Use tabs