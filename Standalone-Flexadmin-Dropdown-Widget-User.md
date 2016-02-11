[Main](/jdesamero/Geko/wiki) → [[Standalone Development]] → [Flexadmin Widgets](Standalone Flexadmin Widgets) → [Dropdown Widget](Standalone Flexadmin Dropdown Widget)

Refer to [Dropdown Widget Section](Standalone Flexadmin Dropdown Widget) for general usage.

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
