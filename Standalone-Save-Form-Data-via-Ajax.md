[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

The Geko Framework utilizes [jQuery](https://jquery.com/) and [Backstab](https://github.com/jdesamero/Backstab)/[Backbone](http://backbonejs.org/) to implement client-side Javascript functionality.

[register.xml](Standalone public etc register.xml)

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


<table><tr><td>
<b>Previous Topic:</b> [[4. Display and Populate a Form|Standalone Display and Populate a Form]]
</td><td>
<b>Next Topic:</b> [[6. Define Service Class|Standalone Define Service Class]]
</td></tr></table>

