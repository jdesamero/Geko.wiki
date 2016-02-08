Create the following file: `.../library/Tmpl/Thing.php`

Enter the following code in the file above:

```php
<?php

//
class Tmpl_ThankYou extends Gloc_Layout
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