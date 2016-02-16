[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

The primary function of the class Geko_App_Entity_Manage is to define the database schema on an entity (see the [Entity and Query Classes](Class-Reference-Entity-and-Query#standalone-deployment) section).

This class is typically sub-classed under the `Gloc` to create the desired structures.

## Definition

```php
<?php

//
class Gloc_Foo_Manage extends Geko_App_Entity_Manage
{
	
	//
	public function start() {
		
		parent::start();
		
		...
		
		return $this;
	}
	
	
}

```


## Instantiation

The Geko_App_Entity_Manage class is a singleton, and the instance of the object is retrieved by calling the `getInstance()` static method. Once the singleton instance has been retrieved, the `init()` method can be called on the instance. This can be done within the `start()` method of the `Gloc_Boostrap` definition.

```php
<?php

class Gloc_Bootstrap extends Geko_App_Bootstrap
{
	...
	
	//
	public function start() {
		
		parent::start();

		...

		$oFooMng = Gloc_Foo_Manage::getInstance();
		$oFooMng->init();
		
		// Or, do it all in one line:
		// Gloc_Foo_Manage::getInstance()->init()
		...
		
		return $this;
		
	}
	
	...	
}

```

Another method to instantiate the manage class is via the `config()` method of the `Gloc_Bootstrap` class, which is called in the [`index.php`](Standalone-index.php) file. This is the preferred method of instantiation.

```php
<?php

...

$oBoot->config( array(
	...	
	'foo.mng' => TRUE
	
) )->init()->run();

```

> **Tip:** The `foo.mng` parameter above is inflected and ultimately resolves to `Gloc_Foo_Manage`. For more information see [Bootstrap Class: Inflection of Configuration Array Members](Class-Reference-Bootstrap#inflection-of-configuration-array-members).