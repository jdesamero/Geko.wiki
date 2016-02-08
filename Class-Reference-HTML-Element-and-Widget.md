Provides a programmatic object-oriented means of generating HTML markup.

`Geko_Html_Element`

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

`Geko_Html_Widget`

`_gw( $sWidget, $aAtts = array(), $mValue = NULL, $aParams = array() )`

