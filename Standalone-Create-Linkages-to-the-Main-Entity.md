[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Metadata Handling](Standalone-Metadata-Handling)

## Create Linkages to the Main Entity

After defining the Meta classes in the [previous section](Standalone-Define-Entity-Meta-Related-Classes), we now need to make slight modifications to the Main Entity classes so that the meta-data handling functionality can be delegated automatically. For this, we need to be aware of a few meta data [plugin classes](Geko-Framework-Features#plugin-classes):

* `Geko_App_Meta_Plugin_Query` (extends `Geko_Entity_Query_Plugin`)
* `Geko_App_Meta_Plugin_Entity` (extends `Geko_Entity_Plugin`)
* `Geko_App_Meta_Plugin_Record` (extends `Geko_Entity_Record_Plugin`)

> **Tip:** We can, for the most part, utilize the classes above directly without the need to sub-class.

## Add Query Plugin Class

In our Query class, we call `addPlugin( ... )` in the `init()` method declaration. We supply name of the plugin class [`Geko_App_Meta_Plugin_Query`](Class-Reference-Standalone-Entity-Metadata-System#geko_app_meta_plugin_query-class) as the first argument. For the second argument, we supply an associative array with an `entity_key` parameter, which will allow for the correct records to be retrieved from the meta-data table.

```php
<?php

class Gloc_Thing_Query extends Geko_App_Entity_Query
{
	...
	
	public function init() {
		...
		
		$this->addPlugin( 'Geko_App_Meta_Plugin_Query', array(
			'entity_key' => 'thing_id'
		) );
		
		parent::init();
		...		
		
		return $this;
	}

	...
}
```

## `Geko_App_Meta_Plugin_Entity` Plugin Class

The `Geko_App_Meta_Plugin_Entity` class implements a number of hook methods that binds the meta-data items that correspond specifically to the entity.

* `constructEnd( ... )` - Retrieves metadata for a particular entity. Basically, we "subset" the results from `Geko_App_Meta_Plugin_Query::setRawEntities()`.
* `getRawMeta( ... )`

In our Entity class, we call `addPlugin( ... )` in the `init()` method declaration.

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{
	...
	
	public function init() {
		
		parent::init();
		...

		$this->addPlugin( 'Geko_App_Meta_Plugin_Entity' );
		...
		
		return $this;
	}
	
	...
}

```

## `Geko_App_Meta_Plugin_Record` Plugin Class

The `Geko_App_Meta_Plugin_Record` class implements a number of hook methods that handles the saving of meta-data. This is accomplished by determining the values that are not native to an entity, and it is then automatically assumed that this is a meta-data value.

* `handleOtherValues( ... )` - A hook method that handles values that **don't** match an entity's keys.
* `beforeDelete( ... )`

In our Record class, we call `addPlugin( ... )` in the `init()` method declaration.

```php
<?php

class Gloc_Thing_Record extends Geko_Entity_Record
{
	...
	
	public function init() {
		...
		
		$this->addPlugin( 'Geko_App_Meta_Plugin_Record' );
		
		parent::init();
		...
		
		return $this;
	}


	...
}
```

<table><tr><td>
<b>Previous Topic:</b> [[6.1. Define Entity Meta Related Classes|Standalone-Define-Entity-Meta-Related-Classes]]
</td><td>
<b>Next Topic:</b> [[6.3. Confirm Metadata is Being Saved|Standalone-Confirm-Metadata-is-Being-Saved]]
</td></tr></table>