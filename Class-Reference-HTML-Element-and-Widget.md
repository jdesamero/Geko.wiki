## Theory of Operation

The `Geko_Html_Element` and `Geko_Html_Widget` classes provide a programmatic object-oriented means of generating HTML markup. This can be very useful when there is a lot of conditional logic involved when generating markup code.

## `Geko_Html_Element` Class

The `Geko_Html_Element` class is the base class of concrete classes such as `Geko_Html_Element_A`, `Geko_Html_Element_Div`, `Geko_Html_Element_Span`, etc. that correspond to HTML tags. The `Geko_Html_Element::create( ... )` factory method returns an instance of `Geko_Html_Element`.

It takes the following arguments:

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sTag` | String (required) | Valid HTML tags | '`a`', '`div`', '`span`', etc. |
| `$aAtts` | Array (optional) | Associative array of corresponding tag attributes | `array( 'title' => ..., 'href' => ... )` (for `<a>` tag) |
| `$mContent` | Mixed (optional) | Tag content | Can be string, an instance of `Geko_Html_Element`, or an array of strings or `Geko_Html_Element` instances |

**Example 1, Basic Usage:**

```php
<?php

$oA = Geko_Html_Element::create( 'a', array(
	'title' => 'Link to Github',
	'href' => 'http://github.com'
), 'Github' );

echo strval( $oA );

// $oA is an instance of Geko_Html_A

```

**Result:**

```html
<a title="Link to Github" href="http://github.com">Github</a>
```

**Example 2, Nested Elements:**

```php
<?php

$oP = Geko_Html_Element::create( 'p', NULL, array(
	Geko_Html_Element::create( 'a', array( ... ), 'Apple' ),
	'Banana',
	Geko_Html_Element::create( 'a', array( ... ), 'Cherry' ),
) );

echo strval( $oP );

// $oP is an instance of Geko_Html_P

```

**Result:**

```html
<p>
	<a ...>Apple</a>
	Banana
	<a ...>Cherry</a>
</p>

```

## `_ge( ... )` Shorthand Function

Code can get verbose pretty quickly when using `Geko_Html_Element::create()`, especially when nesting elements. As an alternative, the `_ge()` function can be used to write shorter code.

```php
<?php

// Below is the same as:
// Geko_Html_Element::create( 'a', array( ... ), 'Apple' )

$oA = _ge( 'a', array( ... ), 'Apple' );

```

## `Geko_Html_Widget` Class

The `Geko_Html_Widget` classes is essentially a composite grouping of `Geko_Html_Element` instances that simplifies the generation of more complex markup groupings. A simple example is an HTML `<select>`, which would have nested `<option>` tags. 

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

