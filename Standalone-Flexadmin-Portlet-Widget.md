Usage:

``_gw( 'portlet', 

The portlet widget takes 3 arguments: 
$aAtts - array of attributes (ex. id, classes, style)
$mValue - what the contents of the portlet will be. Can be plain text, or another widget
$aParams - array of advanced features (optional)

Portlet PHP:

```php
// wherever you want your portlet to appear in echoContent()
<?php _gw(  'portlet', array(
	'cols' => 4,
'color' => 'blue',
'title' => 'This is a portlet',
'format' => 'collapse',
'id' => 'first_portlet'
), '<p>This is text</p>' )->output(); ?>
```

Possible Attribute Values ($aAtts)

cols → integer → number of columns the portlet should be. Must be between 1-12. Default is 12
color → string → red, orange, purple, green, blue, dark-blue (defualt). If not provided, ‘default’ is used
title → string → the header title
id → string → id attribute for the portlet contents div
format → string →  here you can add a flag for a collapse button (‘collapse’). More flags to come.

You can declare all of these, none of them, or any combination.

Possible Values ($mValue)

string → ‘Text’ → can contain HTML markup
another widget → $oWidget → passes another widget into the portlet

Possible Parameters ($aParams)

No parameters as of yet.

This is the HTML that will render from the above code:

```html
<div class="col-lg-4">
	<div class="portlet portlet-default">
		<div class="portlet-heading">
			<div class="portlet-title">
				<h4>This is a portlet</h4>
			</div>
			<div class="portlet-widgets">
				<a data-toggle="collapse" data-parent="#accordion" href="#basicFormExample"><i class="fa fa-chevron-down"></i></a>
			</div>
			<div class="clearfix"></div>
		</div>
		<div id="basicFormExample" class="panel-collapse collapse in">
			<div class="portlet-body">
				<p>This is text</p>
			</div>
		</div>
	</div>
	
</div>
```

**{{{Add screencap of portlet here}}}**
