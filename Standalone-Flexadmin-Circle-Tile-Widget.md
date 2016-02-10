Refer to [Geko_Html_Widget](Class Reference HTML Element and Widget#geko_html_widget-class) for general usage.

**Example:**

```php
<?php

// instantiate widget
$oTile = _gw( 'circle_tile', array(
	'cols_size' => 'lg:3',
	'id' => 'test-tile',
	'color' => 'orange',
	'icon' => 'fa-bolt',
	'href' => 'http://google.ca',
	'title' => 'Testing',
	'footerlinktext' => 'More Info &nbsp;'
), 'This is content' );

// output
echo strval( $oTile );

```

**Result:**

```html
<div id="test-tile" class="col-lg-3">
	<div class="circle-tile">
		<a href="http://google.ca">
			<div class="circle-tile-heading orange">
				<i class="fa fa-bolt fa-3x"></i>
			</div>
		</a>
		<div class="circle-tile-content orange">
			<div class="circle-tile-description text-faded">
				Testing
			</div>
			<div class="circle-tile-number text-faded">
				This is content
			</div>
			<a href="http://google.ca" class="circle-tile-footer">
				More Info <i class="fa fa-chevron-circle-right"></i>
			</a>
		</div>
	</div>
</div>
```

**{{{Add screencap of circle tile here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`color`](Standalone Flexadmin Widgets#the-color-parameter) | String | See: [The `color` Parameter](Standalone Flexadmin Widgets#the-color-parameter) |
| [`cols_size`](Standalone Flexadmin Widgets#the-cols_size-parameter) | Mixed (Array/String) | See: [The `cols_size` Parameter](Standalone Flexadmin Widgets#the-cols_size-parameter) |
| `content` | String |  |
| `footer_link_text` | String |  |
| `href` | String |  |
| [`icon`](Standalone Flexadmin Widgets#the-icon-parameter) | String | See: [The `icon` Parameter](Standalone Flexadmin Widgets#the-icon-parameter) |
| `id` | String |  |
| `title` | String |  |
