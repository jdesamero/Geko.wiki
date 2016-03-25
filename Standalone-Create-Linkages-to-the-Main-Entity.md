[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Metadata Handling](Standalone-Metadata-Handling)

## Create Linkages to the Main Entity

After defining the Meta classes in the [previous section](Standalone-Define-Entity-Meta-Related-Classes), we now need to make slight modifications to the Main Entity classes so that the meta-data handling functionality can be delegated automatically. For this, we need to be aware of a few meta data [plugin classes](Geko-Framework-Features#plugin-classes):

* `Geko_App_Meta_Plugin_Query` (extends `Geko_Entity_Query_Plugin`)
* `Geko_App_Meta_Plugin_Entity` (extends `Geko_Entity_Plugin`)
* `Geko_App_Meta_Plugin_Record` (extends `Geko_Entity_Record_Plugin`)




The Meta Entity (`Gloc_Thing_Meta`) is bound to the the Main Entity (`Gloc_Thing`) via a number of plugins.

* `Geko_App_Meta_Plugin_Query` (extends `Geko_Entity_Query_Plugin`)
	* `setupEntityQuery( ... )`
	* `setRawEntities( ... )` - Retrieves all metadata that corresponds to an **entire** query. This is pretty key as we only do one query for an entire result set, rather than for each record, which would be super inefficient.
* `Geko_App_Meta_Plugin_Entity` (extends `Geko_Entity_Plugin`)
	* `constructEnd( ... )` - Retrieves metadata for a particular entity. Basically, we "subset" the results from `Geko_App_Meta_Plugin_Query::setRawEntities()`.
	* `getRawMeta( ... )`
* `Geko_App_Meta_Plugin_Record` (extends `Geko_Entity_Record_Plugin`)
	* `handleOtherValues( ... )` - A hook method that handles values that **don't** match an entity's keys.
	* `beforeDelete( ... )`

**TO DO:** What is a [plugin class](Geko-Framework-Features#plugin-classes)? What is `Geko_App_Meta_Plugin_Entity`, `Geko_App_Meta_Plugin_Query`, and `Geko_App_Meta_Plugin_Record`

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

```php
<?php

class Gloc_Thing_Record extends Geko_Entity_Record
{
	...
	
	public function init() {
		...
		
		$this->addPlugin( 'Gloc_Thing_Record_Meta' );
		
		parent::init();
		...
		
		return $this;
	}


	...
}
```

This is a new class file that needs to be defined (`.../library/Gloc/Thing/Record/Meta.php`)

```php
<?php

//
class Gloc_Thing_Record_Meta extends Geko_App_Meta_Plugin_Record
{


}
```


<table><tr><td>
<b>Previous Topic:</b> [[6.1. Define Entity Meta Related Classes|Standalone-Define-Entity-Meta-Related-Classes]]
</td><td>
<b>Next Topic:</b> [[6.3. Confirm Metadata is Being Saved|Standalone-Confirm-Metadata-is-Being-Saved]]
</td></tr></table>