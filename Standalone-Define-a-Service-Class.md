[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Set Up Service Class

So, what is a Service class? A Service class is used to process submitted input data (typically `$_POST` or `$_REQUEST`) and return an output, typically JSON formatted data. This in turn is returned as a Javascript object in your Ajax success handler method in the Backstab family setup.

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

> **Tip:** A Service class can be set up or configured to output other forms of data, such as XML or even file output data (`Content-Disposition: attachment; filename="..."`).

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
>		description="I am a meat snack. I am yummy!",
> 		name="beef_jerk",
> 		label="Beef Jerky",
>		thing_type="meat"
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