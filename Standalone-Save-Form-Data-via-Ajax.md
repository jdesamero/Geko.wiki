[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

The Geko Framework utilizes [jQuery](https://jquery.com/) and [Backstab](https://github.com/jdesamero/Backstab)/[Backbone](http://backbonejs.org/) to implement client-side Javascript functionality.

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

[register.xml](Standalone-public-etc-register.xml)

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<data>	
	<scripts>
		<file id="tmpl" src="##geko_template_url##/js/Tmpl.js" dependencies="geko" />
		<file id="tmpl-thing" src="##geko_template_url##/js/Tmpl/Thing.js" dependencies="tmpl" />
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

## Step Two


```xml
...
<scripts>
		
	<file id="tmpl" src="##geko_template_url##/js/Tmpl.js" dependencies="geko" />
	<file id="tmpl-status" src="##geko_template_url##/js/Tmpl/Status.js" dependencies="tmpl geko-jquery-geko_util geko-backstab-family" />
		
	<file id="tmpl-thing" src="##geko_template_url##/js/Tmpl/Thing.js" dependencies="tmpl-status" />
		
</scripts>
...

```

```javascript
...
var scripts = Geko.Params.script;

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	
	script: scripts,
	name: 'thing',
	
	collection: false,
		
	listView: false
		
} ) );

Tmpl.setNamespace( 'Thing', {
...

```

To review, see the [previous section](Standalone-Display-and-Populate-a-Form#display-a-form). Not the container element `<div id="thing_form_container" ...>...</div>`.

```javascript
...
run: function( oParams ) {

	var eThingForm = $( '#thing_form_container' );
	
	var oDetailsModel = new Tmpl.Thing.Details.Model();
	
	var oDetailsView = new Tmpl.Thing.Details.ItemView( {
		el: eThingForm,
		model: oDetailsModel
	} );

}
...
```

## Step Three

```javascript
...

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	...
	collection: false,

	itemView: {
	
		extend: {
			
			events: {
				'submit form': 'submit'
			},
				
			submit: function( e ) {
				
				console.log( 'Form was submitted' );
					
				return false;
			}
		}
		
	},
		
	listView: false

} ) );
...

```

Click the `Save` button and you should see the result below in the Javascript console.

**Result:**

```
In Javascript Console:

> Form was submitted
```

## Step Four

```javascript
...

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	...
	
	model: {

		extend: {
				
			defaults: {
				'name': '',
				'label': '',
				'thing_type': '',
				'description': ''
			}
				
		}
			
	},

	collection: false,

	itemView: {
	
		extend: {

			...
				
			submit: function( e ) {
				
				console.log( this.getModelDataFromElem() );
					
				return false;
			}
		}
		
	},
		
	listView: false

} ) );
...
```

```
In Javascript Console:

>  Object {
>	name="beef_jerky",
> 	label="Beef Jerky",
> 	thing_type="meat",
>	description="I am a meat snack."
> }
```

<table><tr><td>
<b>Previous Topic:</b> [[4. Display and Populate a Form|Standalone-Display-and-Populate-a-Form]]
</td><td>
<b>Next Topic:</b> [[6. Define Service Class|Standalone-Define-Service-Class]]
</td></tr></table>

