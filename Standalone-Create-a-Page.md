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

The page can then be accessed from the following URL: `http://<some domain>/thing/` or if the deployment is in a sub directory `http://<some domain>/<sub-directory>/thing/`


