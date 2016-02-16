[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets) → [Dropdown Widget](Standalone-Flexadmin-Dropdown-Widget)

Refer to [Dropdown Widget Section](Standalone-Flexadmin-Dropdown-Widget) for general usage.

**Example:**

```php
<?php

$aMessages = array(
	array(
		'name' => 'Jane Smith',
		'image' => 'http://somedomain.com/img/user-profile-1.jpg',
		'message' => 'Hi again! I wanted to let you know that the order...',
		'time' => '12 minutes ago'
	),
	array(
		'name' => 'Roddy Austin',
		'image' => 'http://somedomain.com/img/user-profile-2.jpg',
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
				<img src="http://somedomain.com/img/user-profile-1.jpg" alt="Avatar of: JAne Smith" class="img-circle">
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
				<img src="http://somedomain.com/img/user-profile-2.jpg" alt="Avatar of: Roddy Austin" class="img-circle">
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
