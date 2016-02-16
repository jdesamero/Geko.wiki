[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

// define column formatting
$aColumns = array(
	'num' => '#',
	'first_name' => 'First Name',
	'last_name' => 'Last Name',
	'username' => array(
		'title' => 'Username',
		'align' => 'right'
	)
);

// define table rows/columns
$aTableValues = array(
	array(
		'num' => 1,
		'first_name' => 'Mark',
		'last_name' => 'Otto',
		'username' => '@mdo'				
	),
	array(
		'_class' => 'custom-class',
		'num' => 2,
		'first_name' => 'Jacob',
		'last_name' => 'Thornton',
		'username' => '@fat'				
	)
);

// instantiate widget
$oTableWidget = _gw( 'table', array(
	'columns' => $aColumns,
	'format' => 'bordered|condensed|striped|hover',
	'color' => 'green'
), $aTableValues );

// output
echo strval( $oTableWidget );

```

**Result:**

```html
<div class="table-responsive">
	<table class="table table-striped table-bordered table-hover table-condensed table-green">
		<thead>
			<tr>
				<th>#</th>
				<th>First Name</th>
				<th>Last Name</th>
				<th class="right">Username</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>1</td>
				<td>Mark</td>
				<td>Otto</td>
				<td>@mdo</td>
			</tr>
			<tr class="custom-class">
				<td>2</td>
				<td>Jacob</td>
				<td>Thornton</td>
				<td>@fat</td>
			</tr>
		</tbody>
	</table>
</div>
```

**{{{Add Screenshot of Generated Table Here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`color`](Standalone-Flexadmin-Widgets#the-color-attribute) | String | See: [The `color` Attribute](Standalone-Flexadmin-Widgets#the-color-attribute) |
| `columns` | Array |  |
| [`content`](Standalone-Flexadmin-Widgets#the-content-attribute) | Array | See: [The `content` Attribute](Standalone-Flexadmin-Widgets#the-content-attribute) |
| `format` | String | `bordered`, `condensed`, `striped`, `hover` |
