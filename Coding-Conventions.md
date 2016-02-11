[Main](/jdesamero/Geko/wiki)

The purpose of these coding conventions is to ensure that code is written in a consistent manner. This has a number of key benefits as it makes the code:

* more readable
* easier to maintain
* easier to share between developers

The **Geko Framework** makes heavy use of inflected values in a number of places (eg: `getSomeStuff()` corresponds to `$aValues[ 'some_stuff' ]`) in an attempt to reduce the need for boilerplate code. Therefore, it's key to use camel-cased values, or lower-cased and underscored names where required.

# HTML

Use double quotes (`""`) for attributes, not single quotes (`''`).

```html

<!-- do this -->
<a href="index.html" title="Link to Home Page">Home</a>

<!-- not this -->
<a href='index.html' title='Link to Home Page'>Home</a>

```

Tags that have no content, such as `br` and `input` should end in ` />` and not just `>`.

```html

<!-- do this -->
<input type="text" name="foo" value="" /><br />

<!-- not this -->
<input type="text" name="foo" value=""><br>

```

# CSS

Class names should be lower-cased and underscored, not camel-cased.

```css

/* do this */
a.big_letters {
	...
}

/* not this */
a.BigLetters {
	...
}

```

# PHP

## Variable Names

Variable names should be camel-cased. Name should be prefixed with single letter code indicating type. A simplified variation of the [[Hunagrian Notation|https://en.wikipedia.org/wiki/Hungarian_notation]] is employed. The idea is to eliminate the guesswork in determining the type of value a variable may hold.

| Prefix | Variable Type | Example |
| --- | --- | --- | 
| b | Boolean | `$bContinue = TRUE;` |
| i | Integer | `$iCount = 100;` |
| f | Float | `$fPi = 3.14;` |
| s | String | `$sValue = 'Foo bar baz';` |
| a | Array | `$aIds = array( 101, 102, 103 );` |
| o | Object | `$oDate = new DateTime( ... );` |
| r | Resource | `$rResult = mysql_query( ... );` |
| c | Callback | `$cStuff = function( ... ) { return ...; };` |
| m | Mixed | `$mValue = ( ... ) ? array() : 'some value' ;` |

## Class/Method Names

The naming and organization of class files, which reflects the actual class names follows that of [Zend Framework](http://framework.zend.com/manual/1.12/en/coding-standard.naming-conventions.html). This allows for the auto-loading of classes so that they don't have to be `require`'d explicitly.

**Naming of Files**

* Classes are organized hierarchically into folders
* A folder or PHP file should only contain alpha-numeric characters. Spaces (` `), underscores (`_`), dashes (`-`) and other special are not allowed. The only exception is that a PHP file would have a `.php` file extension.
* Files and folders should be camel-cased, with the first character always capitalized

**Naming of Classes/Properties/Methods**

* The name of the class itself follows the hierarchy of the file structure. For instance, if the file hierarchy is `Geko/Foo/SomeStuff.php` the name of the class would be `Geko_Foo_SomeStuff`.
* Properties follow the same naming conventions for variables mentioned above. If a class is meant to be sub-classed, then protected properties should be prefixed with an underscore (`_`).
* Method names should be camel-cased, always beginning in lowercase.

**Other Notes**

* There should only be one class per file.
* File does not need to end in `?>`. In fact, this should be avoided.

**Sample File Hierarchy**

	library/
		Geko/
			Foo.php
			Bar/
				Baz.php
				SomeThing.php
			Bar.php
		Geko.php

`library/Geko.php`

```php
<?php

class Geko
{
	protected $_sName = '';
	
	public function __construct() {
		...
	}
	
	public function doSomeStuff( $sValue ) {
		return ...;
	}
}

```

`library/Geko/Foo.php`

```php
<?php

class Geko_Foo
{
	...
	
	public function doOtherStuff() {
		$this->_sName = ...;
		...
	}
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

## Function Names

If possible, standalone functions should be avoided. Better to have them as static methods to prevent any naming conflicts, and keeps code more organized.

## Indentation/Spacing

Use tabs when indenting (rather than multiple spaces)

Use space in expressions to separate operators make things more readable.

```php
<?php

// do this
$aValues = array( 1, 2, 3, $aFoo[ 'some_stuff' ], $this->getStuff( $sParam ) );

// don't this
$aValues=array(1,2,3,$aFoo['some_stuff'],$this->getStuff($sParam));

```

## Other

**Costants**

Constants should only use upper-cased alphanumeric characters and underscores (`_`). This also applies for `TRUE`, `FALSE`, and `NULL`.

```php
<?php

// do this
define( 'SOME_NUMBER', 12345 );
$bValue = ( NULL === $iSome ) ? TRUE : FALSE ;

// not this
define( 'SoMe_NuMBeR', 12345 );
$bValue = ( null === $iSome ) ? true : false ;

```

**Comparison**

When comparing values, the literal should go to the left of the expression to prevent accidental assignment.

```php
<?php

// do this
if ( 123 == $iSomeNum ) {
	...
} 

// not this
if ( $iSomeNum == 123 ) {
	// helps prevent a mistake like the following, which may be tricky to debug:
	// if ( $iSomeNum = 123 ) ...
	...
} 


```

**Strings**

Use single quotes (`''`) for string literals, double quotes (`""`) if there are escape characters such as `\n`, `\t`, etc.

```php
<?php

$sValue = 'Do some stuff';			// This is preferred to the one below
$sValue = "Do some stuff";

$sFoo = "\tDo some other stuff\n";		// Has escape characters, so use double quotes

```

Use `sprintf()` instead of dot (`.`) operator when concatenating strings. It's a little more verbose, but makes code a little more readable.

```php
<?php

// preferred way of doing things
$sFoo = sprintf( '%s %s', $sFirstName, $sLastName );

// try not to do this
$sFoo = $sFirstName . ' ' . $sLastName;

```

# Javascript

## Variable Names

As with PHP, variable names should be camel-cased. Name should be prefixed with single letter code indicating type.

| Prefix | Variable Type | Examples |
| --- | --- | --- |
| b | Boolean | `var bContinue = true;` |
| i | Integer | `var iCount = 100;` |
| f | Float | `var fPi = 3.14;` |
| s | String | `var sValue = 'Foo bar baz';` |
| a | Array | `var aIds = [ 101, 102, 103 ];` |
| o | Object | `var oDate = new Date( ... );` |
| c | Callback | `var cStuff = function( ... ) { return ...; };` |
| m | Mixed | `var mValue = ( ... ) ? [] : 'some value' ;` |
| e | jQuery Element | `var eTd = $( 'table > tbody > tr > td' );` |
