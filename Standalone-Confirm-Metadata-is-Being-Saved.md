[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Metadata Handling](Standalone-Metadata-Handling)

Now that we've done all that work, we should now be able to save arbitrary meta-data for our entity (using `set*()` and `save()` methods).

> **Tip:** The data should be saved to the [meta-data table](Standalone-Geko-Framework-Database-Schema#meta-data-tables) of the entity.

```php
<?php

//
class Tmpl_Thing extends Gloc_Layout
{

	public function echoContent() {
		
		$oThing = $this->newThing( 'banana' );
		$oThing
			->setMessage( 'I am a tasty banana!' )
			->save()
		;
		
	}
	
}
```

Okay, so run the script above once. Next, we comment the code that saves the data. We then call the appropriate `get*()` method to confirm that we're able to retrieve the saved meta-data.

```php
<?php
...

$oThing = $this->newThing( 'banana' );

/* /
$oThing
	->setMessage( 'I am a tasty banana!' )
	->save()
;
/* */

$oThing->echoMessage();

// we can also do 
// $sMsg = $oThing->getMessage();

...
```

**Result:**

```
I am a tasty banana!
```

<table><tr><td>
<b>Previous Topic:</b> [[6.2. Create Linkages to the Main Entity|Standalone-Create-Linkages-to-the-Main-Entity]]
</td><td>
<b>Next Topic:</b> [[7. Working with Taxonomies|Standalone-Working-with-Taxonomies]]
</td></tr></table>