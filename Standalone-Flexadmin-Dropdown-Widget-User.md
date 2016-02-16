[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets) → [Dropdown Widget](Standalone-Flexadmin-Dropdown-Widget)

Refer to [Dropdown Widget Section](Standalone-Flexadmin-Dropdown-Widget) for general usage.

**Example:**

```php
<?php

$aMessages = array( ... );

$aUserActionItems = array(
	array(
		'title' => 'My Profile',
		'icon' => 'user',
		'href' => 'http://somedomain.com/profile/',
	array(
		'title' => 'My Messages',
		'icon' => 'envelope',
		'href' => 'http://somedomain.com/mailbox/',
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
	<a href="http://somedomain.com/profile/">
		<i class="fa fa-user"> ::before </i>
		My Profile
	</a>
</li>
<li>
	<a href="http://somedomain.com/mailbox/">
		<i class="fa fa-envelope"> ::before </i>
		<span class="badge green pull-right">6</span>
		My Messages
	</a>
</li>
<li class="divider"></li>
<li>
	<a href="#">
		<i class="fa fa-gear"> ::before </i>
		Settings
	</a>
</li>
```
