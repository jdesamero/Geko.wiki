Refer to [Flexadmin Widgets Section](Standalone Flexadmin Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

$aAlerts = array(
	array( ... ),
	array( ... ),
	...
);

// instantiate widget
$oDropdown = _gw( 'dropdown', array(
	'type' => 'alert',
	'icon' => 'bell',
	'format' => 'link_class|show_num_items|scroll',
	'header' => '##num_items## New Alerts',
	'footer' => array(
		'title' => 'View All Alerts',
		'href' => sprintf( '%s/ref/message-center/alerts/', GEKO_STANDALONE_URL )
	)
), $aAlerts );

// output
echo strval( $oDropdown );

```

**Result:**

```html
<a href="#" data-toggle="dropdown" class="dropdown-toggle alert-link">
	<i class="fa fa-bell"> ::before </i>
	<span class="number">9</span>
	<i class="fa fa-caret-down"> ::before </i>
</a>
<ul class="dropdown-menu dropdown-alert dropdown-scroll">
	<li class="dropdown-header">
		<i class="fa fa-bell"></i>9 New Alerts
	</li>
	<div class="slimScrollDiv" style="[styles]">
		<li id="alert_scroll" style="[styles]">
			<ul class="list-unstyled">
				<!-- DropDown Items -->
			</ul>
		</li>
	</div>
	<li class="dropdown-footer">
		<a href="[your URL]">View All Alerts</a>
	</li>
</ul>
```

**{{{Add screencap of portlet here}}}**

## Dropdown Types

| Type |
| --- |
| [`alert`](Standalone Flexadmin Dropdown Widget Alert) |
| [`message`](Standalone Flexadmin Dropdown Widget Message) |
| [`task`](Standalone Flexadmin Dropdown Widget Task) |
| [`user`](Standalone Flexadmin Dropdown Widget User) |

