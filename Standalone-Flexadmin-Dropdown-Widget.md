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

### Alert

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

### Message

**Example:**

```php
<?php

$aMessages = array(
	array(
		'name' => 'Jane Smith',
		'image' => sprintf( '%s/img/user-profile-1.jpg', GEKO_TEMPLATE_URL ),
		'message' => 'Hi again! I wanted to let you know that the order...',
		'time' => '12 minutes ago'
	),
	array(
		'name' => 'Roddy Austin',
		'image' => sprintf( '%s/img/user-profile-2.jpg', GEKO_TEMPLATE_URL ),
		'message' => 'Thanks for the info, if you need anything from...',
		'time' => '3:39 PM'
	)
);

```

**Result:**

```html
<li>
	<a href="#">
		<div class="row">
			::before
			<div class="col-xs-2">
				<img src="[your image source]" alt="Avatar of: JAne Smith" class="img-circle">
			</div>
			<div class="col-xs-10">
				<p>
					<strong>Jane Smith</strong>
					": Hi Again! I wanted to let you know that the order..."
				</p>
				<p class="small">
					<i class="fa fa-clock-o"> ::before </i>
					12 minutes ago
				</p>
			</div>
		</div>
	</a>
</li>
<li>
	<a href="#">
		<div class="row">
			::before
			<div class="col-xs-2">
				<img src="[your image source]" alt="Avatar of: Roddy Austin" class="img-circle">
			</div>
			<div class="col-xs-10">
				<p>
					<strong>Roddy Austin</strong>
					": Thanks for the info, if you need anything from..."
				</p>
				<p class="small">
					<i class="fa fa-clock-o"> ::before </i>
					3:39 PM
				</p>
			</div>
		</div>
	</a>
</li>
```

### Task

**Example:**

```php
<?php

$aTasks = array(
	array(
		'details' => 'Call Ticket #2032',
		'format' => 'striped|active',
		'percent' => 72,
		'status' => 'warning'
	),
	array(
		'details' => 'Emergency Maintenance',
		'format' => 'striped',
		'percent' => 36,
		'status' => 'danger'
	)
);

```

**Result:**

```html
<li>
	<a href="#">
		<p>
			Call Ticket #2032
			<span class="pull-right">
			<strong>72%</strong>
		</p>
		<div class="progress progress-striped active">
			<div role="progressbar" aria-valuenow="72" aria-valuemin="0" aria-valuemax="100" style="width: 72%;" class="progress-bar progress-bar-warning"></div>
		</div>
	</a>
</li>
<li>
	<a href="#">
		<p>
			Emergency Maintenance
			<span class="pull-right">
			<strong>36%</strong>
		</p>
		<div class="progress progress-striped">
			<div role="progressbar" aria-valuenow="36" aria-valuemin="0" aria-valuemax="100" style="width: 36%;" class="progress-bar progress-bar-danger"></div>
		</div>
	</a>
</li>
```

### User

**Example:**

```php
<?php

$aUserActionItems = array(
	array(
		'title' => 'My Profile',
		'icon' => 'user',
		'href' => sprintf( '%s/profile/', GEKO_STANDALONE_URL )
	),
	array(
		'title' => 'My Messages',
		'icon' => 'envelope',
		'href' => sprintf( '%s/ref/message-center/mailbox/', GEKO_STANDALONE_URL ),
		'badge' => array(
			'color' => 'green',
			'format' => 'pull_right',
			'value' => count( $aMessages )
		)
	),
	array(
		'format' => 'divider'
	),
	array(
		'title' => sprintf( 'Settings' ),
		'icon' => 'gear'
	)
);

```

**Result:**

```html
<li>
	<a href="[your profile URL]">
		<i class="fa fa-user"> ::before </i>
		My Profile
	</a>
</li>
<li>
	<a href="[your mailbox URL]">
		<i class="fa fa-envelope"> ::before </i>
		<span class="badge green pull-right">6</span>
		My Messages
	</a>
</li>
<li class="divider"></li>
<li>
	<a href="[your settings URL]">
		<i class="fa fa-gear"> ::before </i>
		Settings
	</a>
</li>
```
