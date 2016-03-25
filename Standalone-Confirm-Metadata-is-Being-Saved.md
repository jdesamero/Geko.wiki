[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Metadata Handling](Standalone-Metadata-Handling)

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
// result should be "I am a tasty banana!"

...
```

<table><tr><td>
<b>Previous Topic:</b> [[6.2. Create Linkages to the Main Entity|Standalone-Create-Linkages-to-the-Main-Entity]]
</td><td>
<b>Next Topic:</b> [[7. Working with Taxonomies|Standalone-Working-with-Taxonomies]]
</td></tr></table>