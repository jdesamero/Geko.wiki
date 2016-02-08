## Create the Template Class File

Create the following file: `.../library/Tmpl/Thing.php`

Enter the following code in the file above:

```php
<?php

//
class Tmpl_Thing extends Gloc_Layout
{
		
	//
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

## Inflection

The class naming convention follows a mixed-case/camel-case format, and sub-directories are denoted by underscores (_). Directories can be nested to however many levels. If a directory or file name is camel-cased (`FooBar`), it will be inflected as lower-case with words being separated by dashes (`-`).

Examples:

| Class Name | URL | URL with Sub-directory |
| --- | --- | --- |
| `Tmpl/Thing.php` | `http://<some-domain>/thing/` | `http://<some-domain>/<sub-directory>/thing/` |
| `Tmpl/Some/Thing.php` | `http://<some-domain>/some/thing/` | `http://<some-domain>/<sub-directory>/some/thing/` |
| `Tmpl/Some/Other/Thing.php` | `http://<some-domain>/some/other/thing/` | `http://<some-domain>/<sub-directory>/some/other/thing/` |
| `Tmpl/Some/CoolThing.php` | `http://<some-domain>/some/cool-thing/` | `http://<some-domain>/<sub-directory>/some/cool-thing/` |

