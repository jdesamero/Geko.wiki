[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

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
			'choices' => $aThingTypes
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
	<div class="col-lg-4">
		<form>
			<?php echo strval( $oFormControls ); ?>
			<button type="submit" class="btn btn-default">Save<span></span></button>
		</form>
	</div>
	<?php
	
}

```
