[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

The `Geko_Html_Element` and `Geko_Html_Widget` classes provide a programmatic object-oriented means of generating HTML markup. This can be very useful when there is a lot of conditional logic involved when generating markup code.

## `Geko_Html_Element` Class

The `Geko_Html_Element` class is the base class of concrete classes such as `Geko_Html_Element_A`, `Geko_Html_Element_Div`, `Geko_Html_Element_Span`, etc. that correspond to HTML tags. The `Geko_Html_Element::create( ... )` factory method returns an instance of `Geko_Html_Element`.

It takes the following arguments:

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sTag` | String (required) | Valid HTML tags | `a`, `div`, `span`, etc. |
| `$aAtts` | Array (optional, default value: `array()`) | Associative array of corresponding tag attributes | `array( 'title' => ..., 'href' => ... )` (for `<a>` tag) |
| `$mContent` | Mixed (optional, default value: `NULL`) | Tag content | Can be string, an instance of `Geko_Html_Element`, or an array of strings or `Geko_Html_Element` instances |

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

### `_ge( ... )` Shorthand Function

Code can get verbose pretty quickly when using `Geko_Html_Element::create()`, especially when nesting elements. As an alternative, the `_ge()` function can be used to write shorter code.

```php
<?php

// Below is the same as:
// Geko_Html_Element::create( 'a', array( ... ), 'Apple' )

$oA = _ge( 'a', array( ... ), 'Apple' );

```

### `Geko_Html_Element` Methods

Calling the `output()` method on the object instance is the same as performing an `echo strval()`.

```php
<?php

$oA = _ge( 'a', ... );

$oA->output();

// above is the same as:
// echo strval( $oA )

```

The `append()` and `prepend()` methods can be used to add elements to a tag after it has been instantiated.

```php
<?php

$oP = _ge( 'p', ... );

// plain text
$oP->append( 'Text Content' );

// another element
$oP->append( _ge( ... ) );

// array
$oP->append( array( ... ) );

// elements added to the beginning
$oP->prepend( ... );

```

There are a number methods dedicated specifically to the manipulation of the `class` attributes of the element: `addClass()`, `setClass()`, `unsetClass()`, `removeClass()`, and `hasClass()`.

Calling `set*()` methods will set the corresponding attribute for the element.

```php
<?php

$oA = _ge( 'a', ... );

$oA
	->setId( 'someid' )
	->setHref( 'http://github.com' )
;

```

**Result:**

```html
<a id="someid" href="http://github.com">...</a>

```

## `Geko_Html_Widget` Class

The `Geko_Html_Widget` classes is essentially a composite grouping of `Geko_Html_Element` instances that simplifies the generation of more complex markup groupings. A simple example is an HTML `<select>`, which would have nested `<option>` tags.

As with `Geko_Html_Element`, `Geko_Html_Widget` has a `create()` factory method and returns an instance of `Geko_Html_Widget`.

It takes the following arguments:

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sWidgetKey` | String (required) | Valid widget keys | `select`, `text`, `checkbox_multi`, etc. |
| `$aAtts` | Array (optional) | Associative array of corresponding tag attributes | `array( 'id' => ... )` (for `select` or `text`) |
| `$mValue` | Mixed (optional) | This sets the value of the widget |  |
| `$aParams` | Array (optional) | Additional parameters for the widget |  |

**Example:**

```php
<?php

$oSelect = Geko_Html_Widget::create(
	'select',
	array( 'id' => "fruit" ),
	NULL,
	array( 'choices' => array(
		'Apple',
		'Banana',
		'Cherry'			
	) )
);

echo strval( $oSelect );

```

**Result:**

```html
<select id="fruit">
	<option value="0" selected="selected">Apple</option>
	<option value="1">Banana</option>
	<option value="2">Cherry</option>
</select>
```

### `_gw( ... )` Shorthand Function

As with `Geko_Html_Element::create()` and `_ge()`, `Geko_Html_Widget::create()` has a shorthand function `_gw()`.

### `Geko_Html_Widget` Methods

Calling the `output()` method on the object instance is the same as performing an `echo strval()`.

```php
<?php

$oSelect = _gw( 'select', ... );

$oSelect->output();

// above is the same as:
// echo strval( $oSelect )

```

### Pre-defined Widgets

| Widget Class | Key |
| --- | --- |
| `Geko_Html_Widget_Checkbox` | `checkbox` |
| `Geko_Html_Widget_CheckboxMulti` | `checkbox_multi` |
| `Geko_Html_Widget_Hidden` | `hidden` |
| `Geko_Html_Widget_Radio` | `radio` |
| `Geko_Html_Widget_Select` | `select` |
| `Geko_Html_Widget_SelectMulti` | `select_multi` |
| `Geko_Html_Widget_Span` | `span` |
| `Geko_Html_Widget_Text` | `Text` |
| `Geko_Html_Widget_Textarea` | `Textarea` |
