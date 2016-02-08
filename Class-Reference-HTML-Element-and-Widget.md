Provides a programmatic object-oriented means of generating HTML markup.

## `Geko_Html_Element` Class

Each class corresponds to HTML markup tags, such as `&lt;a&gt;`, `&lt;div&gt;`, `<span>`, etc.

`_ge( $sElem, $aAtts = array(), $mContent = NULL )`

```php
<?php

$aAtts = array( ... );
$mContent = NULL;

// call Geko_Html_Element::create( ... ) factory method
$oElem = Geko_Html_Element::create( 'a', $aAtts, $mContent );

// $oElem is an instance of Geko_Html_A

// equivalent to using the Geko_Html_Element::create( ... ) factory method
$oElem2 = _ge( 'a', $aAtts, $mContent );

```
Elements can be nested together to form bigger blocks of markup.

## `Geko_Html_Widget` Class

A composite of `Geko_Html_Element` instances that can generate more complex markup.

`_gw( $sWidget, $aAtts = array(), $mValue = NULL, $aParams = array() )`

```php
<?php

$aAtts = array( ... );
$mContent = NULL;
$aParams = array( ... );

// a "select" widget has instances of <select> and <option> Geko_Html_Element classes
$oWidget = Geko_Html_Widget::create( 'select', $aAtts, $mValue, $aParams );

// $oWidget is an instance of Geko_Html_Widget_Select

$oWidget = _gw( 'select', $aAtts, $mValue, $aParams );

```

