[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Set Up Service Class

```php
<?php

//
class Srv_Thing extends Gloc_Service
{
	
	const STAT_SUCCESS = 1;
	
	const STAT_ERROR = 999;


	//
	public function processUpdate() {
	
		$this
			->setResponseValue( 'request', $_REQUEST )
			->setResponseValue( 'testing', 'abc 123' )
		;
		
	}
	
}

```

## Set Up `Backstab` Family

```javascript
...

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	
	...
	
	model: {
		
		params: {
			autoUrl: 'srv',
			params: '_action=update'
		},
		
		extend: {
			...


```

```javascript
...

itemView: {
	
	...
	
	extend: {
		
		...
		
		submit: function( e ) {
			
			var _this = this;
			
			this.status.reset().loading( true );
			
			this.model.save( this.getModelDataFromElem(), {
				success: function( oModel, oRes ) {
					
					console.log( oRes );
					
					_this.status.loading( false );
				}
			} );
			
			return false;
		},
		
		...

```

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_test_service_class.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_test_service_class.png" width="277" /></a> |
| :---: |
| __Submitted Form Data to Test Service Class Response__ |

```
In Javascript Console:

>  Object {
>	context="service",
>	request= Object {
>		_action="update",
>		description="Please enter a description!",
> 		first_name="Please enter a name!",
> 		label="Please enter a label!",
>		thing_type="Please select a thing type!"
>	},
>	status=999,
>	testing="abc 123"
> }
```

<table><tr><td>
<b>Previous Topic:</b> [[5. Save Submitted Form Data|Standalone-Save-Submitted-Form-Data]]
</td><td>
<b>Next Topic:</b> [[5.2. Define an Entity Record Class|Standalone-Define-an-Entity-Record-Class]]
</td></tr></table>