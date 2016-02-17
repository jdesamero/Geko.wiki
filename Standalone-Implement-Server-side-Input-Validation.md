[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)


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

<table><tr><td>
<b>Previous Topic:</b> [[6.3. Implement Client-side "Success" Notification|Standalone-Implement-Client-side-Success-Notification]]
</td></tr></table>