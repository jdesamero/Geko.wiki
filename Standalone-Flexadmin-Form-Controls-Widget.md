[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Flexadmin Widgets](Standalone-Flexadmin-Widgets)

Refer to [Flexadmin Widgets Section](Standalone-Flexadmin-Widgets#theory-of-operation) for general usage.

**Example:**

```php
<?php

// form controls
$aControls = array(
	'phone' => array(
		'type' => 'text',
		'label' => 'Phone Number',
		'icon' => 'phone'
	),
	'email' => array(
		'type' => 'text',
		'label' => 'Email Address',
		'icon' => 'envelope-o'
	),
	'website' => array(
		'type' => 'text',
		'format' => 'placeholder_label'
	)
);

// form data
$aFormData = array(
	'phone' => '555-555-5555',
	'email' => 'info@site.com',
	'website' => 'www.site.com'
);

// instantiate widget
$oFormControls = _gw( 'form/controls', array(
	'controls' => $aControls
), $aFormData );

// output
echo strval( $oFormControls );

```

**Result:**

> **Note:** The output still needs to be wrapped in the appropriate `<form>` container to render properly.

```html
<div class="form-group">
	<label><i class="fa fa-phone fa-fw"></i> Phone</label>
	<input type="email" name="phone" id="phone" class="form-control" value="555-555-5555">
</div>
<div class="form-group">
	<label><i class="fa fa-envelope-o fa-fw"></i> Email Address</label>
	<input type="email" name="email" id="email" class="form-control" value="info@site.com">
</div>
<div class="form-group">
	<input type="email" name="website" id="website" class="form-control" value="jsmith@website.com" placeholder="Website">
</div>
```

**{{{Add screencap of form controls here}}}**

## Attributes

| Attribute | Type | Allowed Values |
| --- | --- | --- |
| [`content`](Standalone-Flexadmin-Widgets#the-content-attribute) | String | See: [The `content` Attribute](Standalone-Flexadmin-Widgets#the-content-attribute) |
| `controls` | Array |  |