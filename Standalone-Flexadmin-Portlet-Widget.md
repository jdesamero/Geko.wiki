[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

// instantiate widget
$oPortlet = _gw( 'portlet', array(
	'cols_size' => 'lg:4',
	'color' => 'blue',
	'title' => 'This is a portlet',
	'format' => 'collapse',
	'id' => 'first_portlet'
), '<p>This is text</p>' );

// output
echo strval( $oPortlet );

```

**Result:**

```html
<div class="col-lg-4">
	<div class="portlet portlet-default">
		<div class="portlet-heading">
			<div class="portlet-title">
				<h4>This is a portlet</h4>
			</div>
			<div class="portlet-widgets">
				<a data-toggle="collapse" data-parent="#accordion" href="#basicFormExample"><i class="fa fa-chevron-down"></i></a>
			</div>
			<div class="clearfix"></div>
		</div>
		<div id="basicFormExample" class="panel-collapse collapse in">
			<div class="portlet-body">
				<p>This is text</p>
			</div>
		</div>
	</div>
	
</div>
```

**{{{Add screencap of portlet here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`color`](Standalone-Flexadmin-Widgets#the-color-attribute) | String | See: [The `color` Attribute](Standalone-Flexadmin-Widgets#the-color-attribute) |
| [`cols_size`](Standalone-Flexadmin-Widgets#the-cols_size-attribute) | Mixed (Array/String) | See: [The `cols_size` Attribute](Standalone-Flexadmin-Widgets#the-cols_size-attribute) |
| [`content`](Standalone-Flexadmin-Widgets#the-content-attribute) | String | See: [The `content` Attribute](Standalone-Flexadmin-Widgets#the-content-attribute) |
| `format` | String | `collapse` |
| `id` | String |  |
| `title` | String |  |
