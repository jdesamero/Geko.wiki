[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Define Entity Record Class

By simply defining an empty Entity Record class, which is a [related class](Geko-Framework-Features#related-classes) to an entity, we enable `set*()` and `save()` methods via delegation. In a [later section](Standalone-Implement-Server-side-Input-Validation), we'll define functionality that will allow us to implement server-side validation, among many other things.

Create the following file: `.../<project-dir>/library/Gloc/Thing/Record.php`

```php
<?php

//
class Gloc_Thing_Record extends Geko_Entity_Record
{
	
	
	
}

```

## Process Submitted Data in Service Class

We'll now implement the `processUpdate()` method in our [Service class](Standalone-Define-a-Service-Class). First, we'll perform very basic sanitization of the submitted `$_REQUEST` data. We instantiate an instance of our `Thing` entity. We'll call a number of `set*()` methods, then call the `save()` method to commit the submitted values to the database.

> **Tip:** Just like Layout classes, the Service class implements the `new*()` overloaded methods.

As a general pattern, we want to execute all pertinent code in a "try/catch" block. A raised exception is then used to populate a number of error response values. We will in fact use this pattern to implement [server-side input validation](Standalone-Implement-Server-side-Input-Validation) that will let us generate field level error messages, covered in the next section.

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
		
		try {
			
			$sSlug = 'beef_jerky';
			$oThing = $this->newThing( $sSlug );
			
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

<table><tr><td>
<b>Previous Topic:</b> [[5.2. Define Backstab Ajax Parameters|Standalone-Define-Backstab-Ajax-Parameters]]
</td><td>
<b>Next Topic:</b> [[5.4. Implement Client-side "Success" Notification|Standalone-Implement-Client-side-Success-Notification]]
</td></tr></table>