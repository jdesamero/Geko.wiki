[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Theory of Operation

The file `register.xml` (located in `.../<project-dir>/public/etc/register.xml`) is used to map actual Javascript or CSS file paths into an identifier that are unique to each file. The identifiers can then be referenced in a [Layout Class](Standalone-public-etc-register.xml#using-identifiers-in-a-layout-class) and the necessary `<script>` and `<link>` markups be generated automatically. This system handles dependencies between files, ensuring that files are loaded in the correct order, and also ensures that duplicates are not inadvertently loaded.

> **Tip:** The allowed characters in an identifier are: lowercase letters (`a-z`), dashes (`-`), and underscores (`_`) only.

<!--- -->

> **Important:** Under no circumstances should other special characters be used as an identifier, particularly a space (` `). The space character is used as a delimiter for multiple identifiers specified in one string (e.g. `'thing-one thing-two thing-three'`.

An example setup is illustrated below:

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

The parent node is `<data>`. Javascript and CSS mappings then go into their respective `<scripts>` and `<styles>` nodes. Inside the `<scripts>` and `<styles>` nodes go the `<file>` nodes which then map into actual files. The `<file>` nodes have the following attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| `id` | The unique identified for a file. Must contain only lowercase letters (`a-z`), dashes (`-`), and underscores (`_`). | `thing-one`, `foo`, `bar_baz`, etc. |
| `src` | The actual URL which the Javascript or CSS file maps to. If referencing internal files, a [placeholder](Geko Framework-Features#placeholders) may be provided, such as: `##geko_template_url##` | `##geko_template_url##/css/thing.css` or `http://externaldomain.com/cool/script.js` |
| `dependencies` | Identifiers that the file depend on. Multiple identifiers are separated with a space (` `) | `foo`, `bar-baz`, `thing-two thing-three`, etc. |

## Using Identifiers in a Layout Class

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

<link id="thing" rel="stylesheet" type="text/css" href="http://somedomain.com/someproject/public/css/thing.css" />
<link id="thing-bar" rel="stylesheet" type="text/css" href="http://somedomain.com/someproject/public/css/thing_bar.css" />

...
		
<script id="thing" type="text/javascript" src="http://somedomain.com/someproject/public/js/Thing.js"></script>
<script id="other" type="text/javascript" src="http://somedomain.com/someproject/public/js/Other.js"></script>
<script id="thing-bar" type="text/javascript" src="http://somedomain.com/someproject/public/js/Thing/Bar.js"></script>

...

```

### Further Explained: Rendering of `<script>` and `<link>` Tags

The [`Geko_App_Bootstrap`](Class-Reference-Bootstrap#standalone-deployment) class has a `load_ext` component that handles the loading of the `register.xml` file. It has hooks the `Geko_Loader_ExternalFiles` Class which is ultimately responsible for rendering the `<script>` and `<link>` markup code. The `Geko_App_Layout` class implements an `echoHead()` that calls the external files rendering methods, which in turn is called in `doHead()` on `Tmpl_Aux_Main`.

```php
<?php

//
class Tmpl_Aux_Main extends Gloc_Layout
{
	...
	public function echoMain() {
		...

		?><!DOCTYPE html>
		<html lang="en">
		
		<head>
			...
			<!-- "script" and "link" tags rendered here -->
			<?php $this->doHead(); ?>
			...
		</head>
		
		...
		</html>
		<?php
	}
	
	...
}

```
