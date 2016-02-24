[Main](/jdesamero/Geko/wiki) → [Client-side Reference](Geko-Client-side-Reference)

`Geko.Params.script` is populated by the [`getScriptUrls()` method](Class-Reference-Layout#getscripturls-method).

`.../<project-dir>/public/library/Tmpl/Aux/Main.php`

```php
<?php

//
class Tmpl_Aux_Main extends Gloc_Layout
{
	...
	
	public function echoMain() {
		
		$aJsonParams = array(
			'script' => $this->getScriptUrls(),
			...
		);
		
		?><!DOCTYPE html>
		<html lang="en">
		
		<head>
			...
			<script type="text/javascript">
				
				( function() {
					
					var Geko = {
						Params: <?php echo Geko_Json::encode( $aJsonParams ); ?>
					};
					
					this.Geko = Geko;
					
				} ).call( this );
				
			</script>
		...
	}

	...
}

```