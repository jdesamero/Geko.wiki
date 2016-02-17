[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Goal

The goal of this tutorial is to...

## Define a Service Class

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

## Define an Entity Record Class

```php
<?php

//
class Gloc_Thing_Record extends Geko_Entity_Record
{
	
	
	
}

```

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{
	...

	public function init() {
		
		parent::init();
		
		$this->addDelegate( 'Gloc_Thing_Record' );
		
		return $this;
	}

	...

}

```

```php
<?php

class Srv_Thing extends Gloc_Service
{
	...
	
	public function processUpdate() {
	
		$sName = trim( $_REQUEST[ 'name' ] );
		$sLabel = trim( $_REQUEST[ 'label' ] );		
		$sThingType = trim( $_REQUEST[ 'thing_type' ] );
		$sDescription = trim( $_REQUEST[ 'description' ] );
		
		
		$sSlug = 'beef_jerky';
		$oThing = $this->newThing( $sSlug );
		
		
		try {
			
			$oThing
				
				->setName( $sName )
				->setLabel( $sLabel )
				->setThingType( $sThingType )
				->setDescription( $sDescription )
				
				->save()
				
			;
			
		} catch ( Exception $e ) {
				
			$this
				->setResponseValue( 'error', 'exception' )
				->setResponseValue( 'error_msg', $e->getMessage() )
			;
			
		}
		
	}
	
}

```

## Implement Client-side "Success" Notification

```javascript
...

itemView: {
	
	...
	
	extend: {
		
		...
		
		submit: function( e ) {
			
			....
			
			this.model.save( this.getModelDataFromElem(), {
				success: function( oModel, oRes ) {
					
					if ( oRes.error ) {
						
						_this.status.errors( oRes.error_details, oRes.error_msg, oRes.error );							
					
					} else {
						
						_this.status.success( 'Thing was successfully modified!' );
					}
					
					_this.status.loading( false );
				}
			} );
			
			return false;
		},
		
		...
		
	}
	
},
...

```

## Implement Server-side Validation

```php
<?php

//
class Gloc_Thing_Record extends Geko_Entity_Record
{
	
	// input validation
	public function validate( $aValues, $sMode ) {
		
		$aErrors = array();
		
		$aErrors[ 'name' ] = 'Force server-side "name" validation error';
		$aErrors[ 'thing_type' ] = 'Force server-side "thing_type" validation error';
		
		return $aErrors;
		
	}
	
}

```

