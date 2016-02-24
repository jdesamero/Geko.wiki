[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Theory of Operation

Flexadmin widgets are classes that extend [Geko_Html_Widget](Class-Reference-HTML-Element-and-Widget#geko_html_widget-class). This provides a programmatic, server-side way to output Flexadmin markup, rather than manually hard-coding HTML markup.

> **Tip:** [Flexadmin](https://wrapbootstrap.com/theme/flex-admin-responsive-admin-template-WB032SCB1) is responsive admin template based on the [Bootstrap Frontend Framework](http://getbootstrap.com/css/).

The `Geko_Html_Widget::create()` factory method, or the equivalent `_gw()` function takes the following arguments:

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sWidgetKey` | String (required) | Valid widget keys | `portlet`, `table`, `dropdown`, etc. |
| `$aAtts` | Array (optional) | Associative array of Flexadmin attributes | `array( 'cols_size' => ..., 'color' => ... )` (for `portlet` or `circle_tile`) |
| `$mContent` | Mixed (optional) | This sets the contents of the widget |  |
| `$aParams` | Array (optional) | Additional parameters for the widget |  |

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

## Flexadmin Widget Classes

The Flexadmin widget classes are currently defined in `<project>/public/library/Tmpl/Aux/`. The base class is `Tmpl_Aux_Widget`.

| Widget Class | Key | Uses `color` | Uses `col_size` | Uses `content` |
| --- | --- | --- | --- | --- |
| [`Tmpl_Aux_Widget_CircleTile`](Standalone Flexadmin Circle Tile Widget) | `circle_tile` | yes | yes | yes |
| [`Tmpl_Aux_Widget_Dropdown`](Standalone Flexadmin Dropdown Widget) | `dropdown` | no | no | yes |
| [`Tmpl_Aux_Widget_Form_Controls`](Standalone Flexadmin Form Controls Widget) | `form/controls` | no | no | yes |
| [`Tmpl_Aux_Widget_LeftNav`](Standalone Flexadmin Left Nav Widget) | `left_nav` | no | no | yes |
| [`Tmpl_Aux_Widget_Portlet`](Standalone Flexadmin Portlet Widget) | `portlet` | yes | yes | yes |
| [`Tmpl_Aux_Widget_Table`](Standalone Flexadmin Table Widget) | `table` | yes | no | yes |

Each widget will have its own set of applicable attributes, which is covered in their specific sections. Some of the same attributes are applicable to certain widgets.

## The `color` Attribute

| Color | Hex Code |
| --- | --- |
| `blue` | `#2980b9` |
| `dark-blue` | `#34495e` |
| `dark-gray` | `#7f8c8d` |
| `gray` | `#95a5a6` |
| `green` | `#16a085` |
| `light-gray` | `#bdc3c7` |
| `orange` | `#f39c12` |
| `purple` | `#8e44ad` |
| `red` | `#e74c3c` |
| `yellow` | `#f1c40f` |

## The `cols_size` Attribute

| Parameter Value | Type | Resulting Flexadmin Column CSS Class |
| --- | --- | --- |
| `array( 'large' => 3, 'small' => 5 )` | array | `col-lg-3 col-sm-5` |
| `array( 'lg' => 3, 'sm' => 5 )` | array |  `col-lg-3 col-sm-5` |
| `array( 'large' => array( 3, 3 ) )` | array |  `col-lg-3 col-lg-offset-3` |
| `'large:3;small:5'` | string |  `col-lg-3 col-sm-5` |
| `'lg:3;sm:5'` | string | `col-lg-3 col-sm-5` |
| `'large:3|3'` | string | `col-lg-3 col-lg-offset-3` |

## The `content` Attribute

There may be instances where specifying a `$mContent` argument would be cumbersome. It may be alternatively specified as a `content` attribute, with the result being the same.

```php
<?php

$oPortlet = _gw( 'portlet', array( 'content' => '<p>Foo</p>' ) );

// same as:
// _gw( 'portlet', array( ... ), '<p>Foo</p>' );

```

## The `icon` Attribute

Icons are implemented using [Font Awesome](https://fortawesome.github.io/Font-Awesome/). A list of valid icon values can be found [here](https://fortawesome.github.io/Font-Awesome/icons/).