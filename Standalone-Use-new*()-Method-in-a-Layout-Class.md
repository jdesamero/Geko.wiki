[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

Layout classes employ [dynamic class resolution](Geko Framework Features#dynamic-class-resolution) rules via the `new*()` method.

In the following scenario, we are directly instantiating `Gloc_Thing_Query` and `Gloc_Thing` classes:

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

This is equivalent to above, using the `new*()` method:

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

The classes will be resolved in the following order, depending on which is matched first:

* `Thing` → `Gloc_Thing` → `Geko_App_Thing` → `Geko_Thing`
* `Thing_Query` → `Gloc_Thing_Query` → `Geko_App_Thing_Query` → `Geko_Thing_Query`

<table><tr><td>
<b>Previous Topic:</b> [[2.3. Define an Entity Class|Standalone Define an Entity Class]]
</td><td>
<b>Next Topic:</b> [[4. Display and Populate a Form|Standalone Display and Populate a Form]]
</td></tr></table>
