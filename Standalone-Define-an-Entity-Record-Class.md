[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)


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

<table><tr><td>
<b>Previous Topic:</b> [[6.1. Define a Service Class|Standalone-Define-a-Service-Class]]
</td><td>
<b>Next Topic:</b> [[6.3. Implement Client-side "Success" Notification|Standalone-Implement-Client-side-Success-Notification]]
</td></tr></table>