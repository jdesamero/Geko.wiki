[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	
	public function echoContent() {
		
		// retrieve a bunch of entities
		$aThings = new Gloc_Thing_Query( ... );

		// retrieve a single entity
		$oThing = new Gloc_Thing( ... );
		
		...
	}
	
}
```

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	
	public function echoContent() {
		
		// retrieve a bunch of entities
		$aThings = $this->newThing_Query( ... );

		// retrieve a single entity
		$oThing = $this->newThing( ... );
		
		...
	}
	
}
```

Check 1:

* `Thing`
* `Gloc_Thing`
* `Geko_App_Thing`
* `Geko_Thing`

Check 2:

* `Thing_Query`
* `Gloc_Thing_Query`
* `Geko_App_Thing_Query`
* `Geko_Thing_Query`

<table><tr><td>
<b>Previous Topic:</b> [[2.3. Define an Entity Class|Standalone Define an Entity Class]]
</td><td>
<b>Next Topic:</b> [[4. Display and Populate a Form|Standalone Display and Populate a Form]]
</td></tr></table>
