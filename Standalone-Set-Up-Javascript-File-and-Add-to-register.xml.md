[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

## Directory Structure

Project specific Javascript files are saved in the `.../<project-dir>/public/js/` folder. For the sake of consistency, Javascript files meant to work with a particular layout class should follow the same naming convention as the layout class instead.

For instance, if the layout class is `Tmpl_Thing`, then the corresponding Javascript file should be saved in `.../js/Tmpl/Thing.js`.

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

## Create the Javascript File

Let's implement the file `.../js/Tmpl/Thing.js`. All we're doing at this point is setting up the `Tmpl.Thing` Javascript [namespace](Geko-Client-side-Namespacing) (which matches the `Tmpl_Thing` layout class).

> **Tip:** The [`Geko.Params`](Geko-Client-side-Geko-Params-Global) variable is a global Javascript object which contains a number of useful values, such as URL references.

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

## Add the Javascript File to register.xml

To load the Javascript file we created above into the template, first we need to create an entry for the file on [register.xml](Standalone-public-etc-register.xml). Follow the set up outlined below:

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

> **Tip:** What is `tmpl-status` (which maps to file `../js/Tmpl/Status.js`) used for? We'll cover that later in the [Implement `status` Functionality Section](Standalone-Implement-status-Functionality).

In the `Tmpl_Thing` class, we need to set `$_mScripts` to `tmpl-thing`. That should take care of loading the Javascript file and all of its dependencies. We also need to implement `echoHeadLate()`, which has Javascript code that calls `Tmpl.Thing.run()`.

> **Tip:** The `$aJsonParams` PHP array allows us to pass server-side values to the client-side, which is encoded into JSON using the `Geko_Json::encode()` method.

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

To test the code above simply load `http://somedomain.com/thing/` (change URL accordingly to your deployment) and you should get the result below in your Javascript console.

**Result:**

```
In Javascript Console:

> This is the thing...
```


<table><tr><td>
<b>Previous Topic:</b> [[4. Implement Client-side Functionality|Standalone-Implement-Client-side-Functionality]]
</td><td>
<b>Next Topic:</b> [[4.2. Set Up Backstab Family|Standalone-Set-up-Backstab-Family]]
</td></tr></table>
