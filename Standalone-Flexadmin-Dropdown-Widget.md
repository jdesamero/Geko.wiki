[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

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
		'href' => 'http://somedomain.com/alerts/'
	)
), $aAlerts );

// output
echo strval( $oDropdown );

```

**Result (Raw HTML Output):**

```html
<a href="#" data-toggle="dropdown" class="dropdown-toggle alert-link">
	<i class="fa fa-bell"></i>
	<span class="number">2</span> 
	<i class="fa fa-caret-down"></i>
</a>
<ul class="dropdown-menu dropdown-alert dropdown-scroll">
	<li class="dropdown-header">
		<i class="fa fa-bell"></i> 2 New Alerts
	</li>
	<li id="alert_scroll">
		<ul class="list-unstyled">
			<!-- DropDown Items -->
		</ul>
	</li>
	<li class="dropdown-footer">
		<a href="http://somedomain.com/alerts/">View All Alerts</a>
	</li>
</ul>
```

**Result (After jQuery Manipulation):**

The `slimscroll` jQuery plugin is applied to `<li id="alert_scroll">...</li>`.

```html
<a href="#" data-toggle="dropdown" class="dropdown-toggle alert-link">
	<i class="fa fa-bell"> ::before </i>
	<span class="number">2</span>
	<i class="fa fa-caret-down"> ::before </i>
</a>
<ul class="dropdown-menu dropdown-alert dropdown-scroll">
	<li class="dropdown-header">
		<i class="fa fa-bell"></i>2 New Alerts
	</li>
	<div class="slimScrollDiv" style="position: relative; overflow: hidden; width: auto; height: 200px;">
		<li id="alert_scroll" style="overflow: hidden; width: auto; height: 200px;">
			<ul class="list-unstyled">
				<!-- DropDown Items -->
			</ul>
		</li>
	</div>
	<li class="dropdown-footer">
		<a href="http://somedomain.com/alerts/">View All Alerts</a>
	</li>
</ul>
```

**{{{Add screencap of portlet here}}}**

## Dropdown Types

| Type |
| --- |
| [`alert`](Standalone-Flexadmin-Dropdown-Widget-Alert) |
| [`message`](Standalone-Flexadmin-Dropdown-Widget-Message) |
| [`task`](Standalone-Flexadmin-Dropdown-Widget-Task) |
| [`user`](Standalone-Flexadmin-Dropdown-Widget-User) |

