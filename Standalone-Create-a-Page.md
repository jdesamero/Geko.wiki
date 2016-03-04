[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Goal

The goal of this tutorial is to create and define a basic layout class which then resolves to a particular URL. The layout class is used to render the HTML markup for a particular URL.

## Create the Template Class File

Create the following file: `.../<project-dir>/library/Tmpl/Thing.php`

Enter the following code in the file above:

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	
	public function echoContent() {
		
		?>
		<div class="container">
			<div class="row">
				<p>This is a thing</p>
			</div>
		</div>
		<?php
		
	}
	
	
}

```

Note that the class name `Tmpl_Thing` corresponds exactly to the naming convention of the class file (`Tmpl/Thing.php`). This allows for classes to be auto-loaded.

The page can then be accessed from the following URL: `http://<some-domain>/thing/` or if the deployment is in a sub directory `http://<some-domain>/<sub-directory>/thing/`. Not that `.php` is not included in the URL.


**{{{Add Screenshot of Result Here, Include URL of Browser Window}}}**

## Inflection

The class naming convention follows a mixed-case/camel-case format, and sub-directories are denoted by underscores (_). Directories can be nested to however many levels. If a directory or file name is camel-cased (`FooBar`), it will be [inflected](Geko-Framework-Features#inflection) as lower-case with words being separated by dashes (`-`).

**Examples:**

| Class Name | URL | URL with Sub-directory |
| --- | --- | --- |
| `Tmpl/Thing.php` | `http://<some-domain>/thing/` | `http://<some-domain>/<sub-directory>/thing/` |
| `Tmpl/Some/Thing.php` | `http://<some-domain>/some/thing/` | `http://<some-domain>/<sub-directory>/some/thing/` |
| `Tmpl/Some/Other/Thing.php` | `http://<some-domain>/some/other/thing/` | `http://<some-domain>/<sub-directory>/some/other/thing/` |
| `Tmpl/Some/CoolThing.php` | `http://<some-domain>/some/cool-thing/` | `http://<some-domain>/<sub-directory>/some/cool-thing/` |

## Troubleshooting

If you try to load the page and you're seeing a login screen, chances are that the project is set up in a way where all pages are password protected, unless specified as public. To resolve the issue, simply log in to the site; if the page is meant to be public, a rule should be added to `.../<project-dir>/index.php` file.

For more information see the [Bootstrap Class Section](Class-Reference-Bootstrap#standalone-deployment).

```php
<?php

...

$oBoot->config( array(

	...
	
	// add "allow" rules here to make certain pages public
	'router.auth' => array(
		'rules' => array(
			
			// Makes class "Tmpl_Some_CoolThing" public
			'allow: /some/cool-thing/',
			
			// Makes class "Tmpl_Foo" and nested classes ("Tmpl_Foo_Bar", "Tmpl_Foo_Bar_Baz", etc.) public
			'allow: /some/foo/*'
			
		)
	),

	...

) )->init()->run();

```

<table><tr><td>
<b>Next Topic:</b> [[2. Define Entity/Query/Manage Classes|Standalone-Define-Entity-Query-Manage-Classes]]
</td></tr></table>
