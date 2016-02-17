[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Display a Form

We're going to generate a form using the [Flexadmin Form Controls Widget](Standalone-Flexadmin-Form-Controls-Widget). Rather that worrying about generating the raw Flexadmin markup ourselves, we simply provide the necessary values and parameters to generate the form.

We use the `_gw( 'form/controls', ... )` function shorthand to create an instance of the form controls widget.

> **Tip:** The output from the form controls widget needs to be wrapped by `<form>` tags.

```php
<?php
...

//
public function echoContent() {
	
	// thing types
	$aThingTypes = array(
		'fruit' => 'Fruit',
		'meat' => 'Meat',
		'pastry' => 'Pastry'
	);
	
	// form controls
	$aControls = array(
		'name' => array(
			'type' => 'text',
			'icon' => 'user'
		),
		'label' => array(
			'type' => 'text',
			'icon' => 'book'
		),
		'thing_type' => array(
			'type' => 'select',
			'icon' => 'tag',
			'choices' => $aThingTypes,
			'empty_option' => 'Select Thing Type'
		),
		'description' => array(
			'type' => 'textarea',
			'icon' => 'pencil',
			'rows' => 5
		)
	);
	
	// instantiate widget
	$oFormControls = _gw( 'form/controls', array(
		'controls' => $aControls
	) );
	
	?>
	
	...
	<div id="thing_form_container" class="col-lg-4">
		<form>
			<?php echo strval( $oFormControls ); ?>
			<button type="submit" class="btn btn-default">Save<span></span></button>
		</form>
	</div>
	<?php
	
}

```

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_display_form.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_display_form.png" width="277" /></a> |
| :---: |
| __Blank Form__ |

## Populate a Form

By using the Flexadmin Form Controls Widget, we can easily populate the form by supplying an associative array, or an entity object.

### Using an Associative Array

```php
<?php
...

//
public function echoContent() {

	// set up form data
	$aFormData = array(
		'name' => 'black_forest_cake',
		'label' => 'Black Forest Cake',
		'thing_type' => 'pastry',
		'description' => 'I am yummy and delicious!'
	);

	// set up form widget here
	...

	// instantiate widget
	$oFormControls = _gw( 'form/controls', array(
		'controls' => $aControls
	), $aFormData );
	
	// output form here
	...
}

```

> **Tip:** The keys specified in `$aFormData` must match the keys specified in `$aControls`.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_populate_form_with_array.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_populate_form_with_array.png" width="277" /></a> |
| :---: |
| __Form Populated with Associative Array__ |

### Using an Entity Object

```php
<?php
...

//
public function echoContent() {
	
	// set up entity
	$sSlug = 'beef_jerky';
	$oThing = $this->newThing( $sSlug );

	// set up form widget here
	...

	// instantiate widget
	$oFormControls = _gw( 'form/controls', array(
		'controls' => $aControls
	), $oThing );
	
	// output form here
	...
}

```

> **Tip:** The property names of the entity (`$oThing`) must match the keys specified in `$aControls`.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_populate_form_with_entity.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_populate_form_with_entity.png" width="277" /></a> |
| :---: |
| __Form Populated with Entity__ |

<table><tr><td>
<b>Previous Topic:</b> [[2.4. Use `new*()` Method in a Layout Class|Standalone-Use-new*()-Method-in-a-Layout-Class]]
</td><td>
<b>Next Topic:</b> [[4. Implement Client-side Functionality|Standalone-Implement-Client-side-Functionality]]
</td></tr></table>
