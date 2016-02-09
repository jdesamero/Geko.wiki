## Theory of Operation

Flexadmin widgets are classes that extend [Geko_Html_Widget](Class Reference HTML Element and Widget#geko_html_widget-class). This provides a programmatic, server-side way to output Flexadmin markup, rather than manually hard-coding HTML markup.

The Flexadmin widget classes are currently defined here:

```
<project>/
	...
	public/
		...
		library/
			...
			Tmpl/
				...
				Aux/
					...
					Widget/
						CircleTile.php
						Dropdown/
							Alert.php
							Message.php
							Task.php
							User.php
						Dropdown.php
						Form/
							Checkbox.php
							CheckboxMulti.php
							Controls.php
							Group.php
							Hidden.php
							Input.php
							Password.php
							Radio.php
							Select.php
							SelectMulti.php
							Text.php
							Textarea.php
						Indicator/
							Badge.php
							Button.php
							Number.php
							Text.php
						LeftNav.php
						Portlet.php
						Table.php
					Widget.php

```

## `output()` Method

This method is what renders a widget into HTML. Thus, you can define and output your widget all at once, within the markup (HTML) in the `echoContent()` function (as is demonstrated in the above example), or you can define the widget outside the markup and then output it in the markup like so:

```php
<?php

...

public function  echoContent() {

	$oTestPortlet = _gw( 'portlet', array(
		'cols_size' => 'medium:6|3',
		'title' => 'Defined Outside Markup',
		'id' => 'portlet_1',
	), '<p style="color: red">This portlet was defined outside the markup.</p>' );
	 
	?>
	<div class="page-wrapper">
		<h1>This is the markup</h1>
		<?php $oTestPortlet->output(); ?>
	</div>
}

...

```

**{{{Add Screenshot of Portlet Here}}}**

## The `cols_size` Parameter

| Parameter Value | Type | Resulting Flexadmin Column CSS Class |
| --- | --- | --- |
| `array( 'large' => 3, 'small' => 5 )` | array | `col-lg-3 col-sm-5` |
| `array( 'lg' => 3, 'sm' => 5 )` | array |  `col-lg-3 col-sm-5` |
| `array( 'large' => array( 3, 3 ) )` | array |  `col-lg-3 col-lg-offset-3` |
| `'large:3;small:5'` | string |  `col-lg-3 col-sm-5` |
| `'lg:3;sm:5'` | string | `col-lg-3 col-sm-5` |
| `'large:3|3'` | string | `col-lg-3 col-lg-offset-3` |
