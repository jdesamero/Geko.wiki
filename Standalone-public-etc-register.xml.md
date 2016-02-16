[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

## Theory of Operation

The file `register.xml` (located in `.../<project-dir>/public/etc/register.xml`) is used to map actual Javascript or CSS file paths into an identifier.

> **Tip:** The allowed characters in an identifier are: lowercase letters (`a-z`), dashes (`-`), and underscores (`_`) only.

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

**Result:**

```html
<!DOCTYPE html>

<html lang="en">
<head>

...

<link id="thing" rel="stylesheet" type="text/css" href="https://somedomain.com/someproject/public/css/thing.css" />
<link id="thing-bar" rel="stylesheet" type="text/css" href="https://somedomain.com/someproject/public/css/thing_bar.css" />

...
		
<script id="thing" type="text/javascript" src="https://somedomain.com/someproject/public/js/Thing.js"></script>
<script id="other" type="text/javascript" src="https://somedomain.com/someproject/public/js/Other.js"></script>
<script id="thing-bar" type="text/javascript" src="https://somedomain.com/someproject/public/js/Thing/Bar.js"></script>

...

```