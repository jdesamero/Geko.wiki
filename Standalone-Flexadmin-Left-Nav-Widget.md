[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

$aNav = array(
	array(
		'title' => 'Dashboard',
		'href' => 'http://somedomain.com'
	),
	array(
		'title' => 'Building, Units &amp; Contacts',
		'icon' => ' fa fi fi-single-unit',
		'subs' => array(
			array(
				'title' => 'Single Building',
				'href' => 'http://somedomain.com/single-building/'
			),
			array(
				'title' => 'Single Unit',
				'href' => 'http://somedomain.com/single-unit/'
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

> **Note:** The output still needs to be wrapped in the appropriate `<ul>` container to render properly.

```html

<li>
	<a href="http://somedomain.com">
		<i class="fa fa-dashboard"></i> Dashboard
	</a>
</li>
<li class="panel">
	<a href="javascript:;" data-parent="#side" data-toggle="collapse" data-target="#building--units--amp--contacts" class="accordion-toggle">
		<i class="fa fa- fi fi-single-unit"></i> Building, Units &amp; Contacts<i class="fa fa-caret-down"></i>
	</a>
	<ul id="building--units--amp--contacts" class="collapse nav">
		<li>
			<a href="http://somedomain.com/single-building/">
				<i class="fa fa-angle-double-right"></i> Single Building
			</a>
		</li>
		<li>
			<a href="http://somedomain.com/single-unit/">
				<i class="fa fa-angle-double-right"></i> Single Unit
			</a>
		</li>
	</ul>
</li>

```

**{{{Add screencap of left nav here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`content`](Standalone-Flexadmin-Widgets#the-content-attribute) | String | See: [The `content` Attribute](Standalone-Flexadmin-Widgets#the-content-attribute) |

