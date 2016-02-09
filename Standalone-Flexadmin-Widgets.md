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

**Example:**

```php
<?php

$oPortlet = _gw( 'portlet', array(
	'cols_size' => 'medium:6|3',
	'title' => 'Defined Outside Markup',
	'id' => 'portlet_1',
	'color' => 'red'
), '<p style="color: red">This portlet was defined outside the markup.</p>' );

echo strval( $oPortlet );

```

**Result:**

```html
<div id="portlet_1" class="col-md-6 col-md-offset-3">
	<div class="portlet portlet-red">
		<div class="portlet-heading">
			<div class="portlet-title">
				<h4>Defined Outside Markup</h4>
			</div>
			<div class="portlet-widgets"></div>
			<div class="clearfix"></div>
		</div>
		<div class="portlet-body">
			<p style="color: red">This portlet was defined outside the markup.</p>
		</div>
	</div>
</div>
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
