[Main](/jdesamero/Geko/wiki) → [[Standalone Development]] → [Flexadmin Widgets](Standalone Flexadmin Widgets)

Refer to [Flexadmin Widgets Section](Standalone Flexadmin Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

$aNav = array(
	array(
		'title' => 'Dashboard',
		'href' => sprintf( '%s/', GEKO_STANDALONE_URL )
	),
	array(
		'title' => 'Building, Units &amp; Contacts',
		'icon' => ' fa fi fi-single-unit',
		'subs' => array(
			array(
				'title' => 'Single Building',
				'href' => sprintf( '%s/units/single-building/', GEKO_STANDALONE_URL )
			),
			array(
				'title' => 'Single Unit',
				'href' => sprintf( '%s/units/single-unit/', GEKO_STANDALONE_URL )
			),
			...
		)
	),
	...
);

// instantiate widget
$oLeftNav = _gw( 'left_nav', array(), $aNav );

// output
echo strval( $oLeftNav );

```

**Result:**

```html

(Content to come...)

```

**{{{Add screencap of left nav here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`content`](Standalone Flexadmin Widgets#the-content-attribute) | String | See: [The `content` Attribute](Standalone Flexadmin Widgets#the-content-attribute) |

