[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Define Entity/Query/Manage Classes](Standalone-Define-Entity-Query-Manage-Classes)

Layout classes employ [dynamic class resolution](Geko-Framework-Features#dynamic-class-resolution) rules via the `new*()` method.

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

Why go through all this trouble? Let's say, there's an implementation of `Geko_App_Thing` that already exists. If you don't want to create a `Gloc_Thing` sub-class, since you currently have no reason to do so, then you'll be instantiating a `Geko_App_Thing`. If down the road you change your mind and decide that you want to sub-class it, simply implement `Gloc_Thing` (in `.../<project-dir>/public/library/Gloc/Thing.php`) and you're good to go.

<table><tr><td>
<b>Previous Topic:</b> [[2.3. Define an Entity Class|Standalone-Define-an-Entity-Class]]
</td><td>
<b>Next Topic:</b> [[3. Display and Populate a Form|Standalone-Display-and-Populate-a-Form]]
</td></tr></table>
