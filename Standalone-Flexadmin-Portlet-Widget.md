Refer to [Geko_Html_Widget](Class Reference HTML Element and Widget#geko_html_widget-class) for general usage.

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
| [`color`](Standalone Flexadmin Widgets#the-color-parameter) | String | See: [The `color` Parameter](Standalone Flexadmin Widgets#the-color-parameter) |
| [`cols_size`](Standalone Flexadmin Widgets#the-cols_size-parameter) | Mixed (Array/String) | See: [The `cols_size` Parameter](Standalone Flexadmin Widgets#the-cols_size-parameter) |
| `content` | String |  |
| `format` | String | `collapse` |
| `id` | String |  |
| `title` | String |  |
