[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets) → [Dropdown Widget](Standalone-Flexadmin-Dropdown-Widget)

Refer to [Dropdown Widget Section](Standalone-Flexadmin-Dropdown-Widget) for general usage.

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

