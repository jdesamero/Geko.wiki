[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets) → [Dropdown Widget](Standalone-Flexadmin-Dropdown-Widget)

Refer to [Dropdown Widget Section](Standalone-Flexadmin-Dropdown-Widget) for general usage.

**Example:**

```php
<?php

$sAlertTextFormat = 'strong|em|small|pull_right';
$sAlertBadgeFormat = 'pull_right';
		
$aAlerts = array(
	array(
		'color' => 'green',
		'icon' => 'money',
		'details' => 'Order #2931 Received',
		'text' => array(
			'format' => $sAlertTextFormat,
			'value' => '3 minutes ago'
		)
	),
	array(
		'color' => 'blue',
		'icon' => 'comment',
		'details' => 'New Comments',
		'badge' => array(
			'format' => $sAlertBadgeFormat,
			'color' => 'blue',
			'value' => 15
		)
	),
	...
);

```

**Result:**

```html
<li>
	<a href="#">
		<div class="alert-icon pull-left green">
			<i class="fa fa-money"> ::before </i>
		</div>
		Order #2931 Received
		<span class="small pull-right">
			<em><strong>3 minutes ago</strong></em>
		</span>
	</a>
</li>
<li>
	<a href="#">
		<div class="alert-icon pull-left blue">
			<i class="fa fa-comment"> ::before </i>	
		</div>
		New Comments
		<span class="badge blue pull-right">15</span>
	</a>
</li>
```