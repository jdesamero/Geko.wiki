[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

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
| [`color`](Standalone-Flexadmin-Widgets#the-color-attribute) | String | See: [The `color` Attribute](Standalone Flexadmin Widgets#the-color-attribute) |
| [`cols_size`](Standalone-Flexadmin-Widgets#the-cols_size-attribute) | Mixed (Array/String) | See: [The `cols_size` Attribute](Standalone-Flexadmin-Widgets#the-cols_size-attribute) |
| [`content`](Standalone-Flexadmin-Widgets#the-content-attribute) | String | See: [The `content` Attribute](Standalone Flexadmin Widgets#the-content-attribute) |
| `footer_link_text` | String |  |
| `href` | String |  |
| [`icon`](Standalone-Flexadmin-Widgets#the-icon-attribute) | String | See: [The `icon` Attribute](Standalone-Flexadmin-Widgets#the-icon-attribute) |
| `id` | String |  |
| `title` | String |  |
