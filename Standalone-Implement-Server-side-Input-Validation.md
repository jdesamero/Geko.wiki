[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Implement Record Class `validate()` Method

To implement server-side validation, what we do is define a `validate()` method in our [Record class](Standalone-Define-an-Entity-Record-Class), which has two methods: `$aValues` and `$sMode`.

| Argument | Description | Example Values |
| --- | --- | --- |
| `$aValues` | An associative array that holds the current entity field values. | |
| `$sMode` | Current "save" mode. | Either `insert` or `update` |

The method should return an associative array, with keys that correspond to the names of the fields in our [front-end form](Standalone-Display-and-Populate-a-Form). Just to keep things simple for the time being, we'll hard code some error error values.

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

> **Tip:** If `$aErrors` has more than one member (or in other words, not empty), then a `Geko_Entity_Record_Exception` exception will be raised.

## Set Service Class Error Response Values

We also need to do a slight modification of the "try/catch" block in our `processUpdate()` method. We will now specifically catch the `Geko_Entity_Record_Exception` which implements specific methods. The `getErrorTypeLabel()` returns a number of possible values, depending on the nature of the error.

| Key | Error Type Label |
| --- | --- |
| `db` | Database Error |
| `validation` | Validation Error |
| `default` | Unknown Error |

The `getErrorDetails()` is pretty important here, as it basically returns values from the `validate()` method from the Record class.

```php
<?php

class Srv_Thing extends Gloc_Service
{
	...
	
	public function processUpdate() {
	
		...
		
		try {
			
			$oThing
				...
			;
			
		} catch ( Geko_Entity_Record_Exception $e ) {
				
			$this
				->setResponseValue( 'error', $e->getErrorTypeLabel() )
				->setResponseValue( 'error_msg', $e->getMessage() )
				->setResponseValue( 'error_details', $e->getErrorDetails() )
			;

		} catch ( Exception $e ) {
			...
		}
		
	}
	
}

```

## Call Backstab `status.errors()` Method

The `status.errors()` method takes three arguments.

| Argument | `oRes` Context | Description | Example Value |
| --- | --- | --- | --- |
| `oErrors` | `oRes.error_details` | Key-value pairs that correspond to field specific errors. | `{ 'name': ..., 'thing_type': ... }`
| `sMsg` | `oRes.error_msg` | The nature of the error. | "Validation failed!" |
| `sTitle` | `oRes.error` | The type of error. | "Validation Error", "Database Error", etc. |

In the code below, we see how this is implemented in our form submit handler:

```javascript
...

submit: function( e ) {
			
	...
			
	this.model.save( this.getModelDataFromElem(), {
		success: function( oModel, oRes ) {
					
			if ( oRes.error ) {
				
				_this.status.errors( oRes.error_details, oRes.error_msg, oRes.error );			
					
			} else {

				...

```

To test, we simply submit our form.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_server-side-errors.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_server-side-errors.png" width="277" /></a> |
| :---: |
| __Server-side Errors Triggered__ |

<table><tr><td>
<b>Previous Topic:</b> [[5.4. Implement Client-side "Success" Notification|Standalone-Implement-Client-side-Success-Notification]]
</td></td>
<b>Next Topic:</b> [[6. Define Entity Meta Related Classes|Standalone-Define-Entity-Meta-Related-Classes]]
</td></tr></table>