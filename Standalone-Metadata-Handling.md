[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Add Entry to Entity Type Table

> **Note:** This process may be automated in the future.

In order for the metadata system to work, you'll have to ensure that there is an entry for the entity you just created in the entity type table (`##pfx##entity_type`). So, use your favorite MySQL admin tool and create a new record. The important value here is the `slug` field. It has to correspond the underscored and lower-cased inflected value of the entity.

| Example Entity Name | Inflected Value |
| --- | --- |
| `*_Thing` | `thing` |
| `*_SomeCool` | `some_cool` |
| `*_FooBar_Baz_QuuxDelta` | `foo_bar.baz.quux_delta` |

| <a href="http://dev.geekoracle.com/wiki_images/Geko/db_entity_table.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/db_entity_table.png" width="277" /></a> |
| :---: |
| __Listing Page__ |


## Define Entity Meta Related Classes

Continuing from the previous section, these relate to the `Gloc_Thing` entity

* `Gloc_Thing_Meta`
* `Gloc_Thing_Meta_Query`
* `Gloc_Thing_Meta_Manage`
* `Gloc_Thing_Meta_Record`


```php
<?php

//
class Gloc_Thing_Meta_Manage extends Geko_App_Entity_Manage
{
	
	
	protected $_sEntityIdVarName = 'id';
	
	
	//
	public function start() {
		
		parent::start();
		
		$oDb = Geko_App::get( 'db' );
		
		$oSqlTable = new Geko_Sql_Table( $oDb );
		$oSqlTable
			->create( '##pfx##thing_meta', 'tm' )
			->fieldBigInt( 'id', array( 'unsgnd', 'notnull', 'autoinc', 'prky' ) )
			->fieldBigInt( 'thing_id', array( 'unsgnd', 'notnull' ) )
			->fieldInt( 'meta_key_id', array( 'unsgnd', 'notnull' ) )
			->fieldLongText( 'value' )
			->fieldLongText( 'sub_key' )
			->fieldInt( 'sub_key_order', array( 'unsgnd', 'notnull' ) )
		;
		
		Geko_Once::run(
			$oSqlTable->getTableName(),
			array( $this, 'addTable' ),
			array( $oSqlTable, TRUE, TRUE )
		);
		
		return $this;
		
	}
	
	
	
	
}
```

```php
<?php

class Gloc_Thing_Meta_Query extends Geko_App_Entity_Query
{
	
	protected $_bUseManageQuery = TRUE;
	
	
	//
	public function modifyQuery( $oQuery, $aParams ) {
		
		// apply super-class manipulations
		$oQuery = parent::modifyQuery( $oQuery, $aParams );
		
		
		$oQuery
			
			->field( 'mk.slug', 'meta_key' )
			
			->joinLeft( '##pfx##meta_key', 'mk' )
				->on( 'mk.id = tm.meta_key_id' )
			
		;
		
		
		//// filters
		
		//
		if ( $mThingId = $aParams[ 'thing_id' ] ) {
			$oQuery->where( 'tm.thing_id * ($)', $mThingId );
		}
		
		
		return $oQuery;
	}

}
```

```php
<?php

//
class Gloc_Thing_Meta extends Geko_App_Entity
{
	
	protected $_sEntityIdVarName = 'id';
	
	
	
}
```

```php
<?php

// this is a Geko_Entity_Record → Geko_Delegate
class Gloc_Thing_Meta_Record extends Geko_App_Meta_Delegate_Record
{



}
```

## Create Linkages to the Main Entity

The Meta Entity (`Gloc_Thing_Meta`) is bound to the the Main Entity (`Gloc_Thing`) via a number of plugins.

* `Geko_App_Meta_Plugin_Query` (extends `Geko_Entity_Query_Plugin`)
	* `setupEntityQuery( ... )`
	* `setRawEntities( ... )` - Retrieves all metadata that corresponds to an **entire** query. This is pretty key as we only do one query for an entire result set, rather than for each record, which would be super inefficient.
* `Geko_App_Meta_Plugin_Entity` (extends `Geko_Entity_Plugin`)
	* `constructEnd( ... )` - Retrieves metadata for a particular entity. Basically, we "subset" the results from `Geko_App_Meta_Plugin_Query::setRawEntities()`.
	* `getRawMeta( ... )`
* `Geko_App_Meta_Plugin_Record` (extends `Geko_Entity_Record_Plugin`)
	* `handleOtherValues( ... )` - A hook method that handles values that **don't** match an entities keys.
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

