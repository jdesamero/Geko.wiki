[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

## Directory Structure

```
.../<project-dir>/
	public/
		js/
			Tmpl/
				Thing.js
		library/
			Tmpl/
				Thing.php
```

Javascript...

```javascript
( function() {
	
	var Geko = this.Geko;
	var Gloc = this.Gloc;
	
	var Tmpl = this.Tmpl;
	
	var $ = this.jQuery;
	
	var scripts = Geko.Params.script;
	
	
	Tmpl.setNamespace( 'Thing', {
		
		run: function( oParams ) {

			console.log( 'This is the thing...' );
		}
		
	} );
	
} ).call( this );
```



```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<data>	
	<scripts>
		
		<file id="tmpl" src="##geko_template_url##/js/Tmpl.js" dependencies="geko" />
		<file id="tmpl-status" src="##geko_template_url##/js/Tmpl/Status.js" dependencies="tmpl geko-jquery-geko_util geko-backstab-family" />

		<file id="tmpl-thing" src="##geko_template_url##/js/Tmpl/Thing.js" dependencies="tmpl-status" />
		
	</scripts>
	...
</data>
```

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
		
	protected $_mScripts = 'tmpl-thing';
	
	
	public function echoHeadLate() {
		
		$aJsonParams = array();
		
		?>
		<script type="text/javascript">
			
			var oParams = <?php echo Geko_Json::encode( $aJsonParams ); ?>;
			
			jQuery( document ).ready( function( $ ) {
				
				Tmpl.Thing.run( oParams );
				
			} );
			
		</script>		
		<?php
	}
	...

}

```

**Result:**

```
In Javascript Console:

> This is the thing...
```


<table><tr><td>
<b>Previous Topic:</b> [[5. Implement Client side Functionality|Standalone-Implement-Client-side-Functionality]]
</td><td>
<b>Next Topic:</b> [[5.2. Set up `Backstab` Family|Standalone-Set-up-Backstab-Family]]
</td></tr></table>
