[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

**Setup:**

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<data>
	
	<!-- JavaScript -->
	<scripts>
		
		<file id="thing" src="##geko_template_url##/js/Thing.js" />
		<file id="other" src="##geko_template_url##/js/Other.js" />
		
		<file id="thing-bar" src="##geko_template_url##/js/Thing/Bar.js" dependencies="thing other" />
		
	</scripts>
	
	<!-- css -->
	<styles>
		
		<file id="thing" src="##geko_template_url##/css/thing.css" />
		
		<file id="thing-bar" src="##geko_template_url##/css/thing_bar.css" dependencies="thing" />
		
	</styles>
	
</data>
```

**Example:**

```php
<?php

//
class Tmpl_Thing extends Gloc_Layout
{
	
	protected $mStyles = 'thing-bar';
	protected $mScripts = 'thing-bar';
	...

}

```

