[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Metadata Handling](Standalone-Metadata-Handling)

## Define Entity Meta Related Classes

Continuing from the previous sections, we'll create a set of metadata handling classes for the `Gloc_Thing` entity. What we're basically doing is creating a `Meta` sub-hierarchy under `Gloc_Thing`, which also has a full contingent of [related classes](Geko-Framework-Features#related-classes).

* `Gloc_Thing_Meta`
* `Gloc_Thing_Meta_Query`
* `Gloc_Thing_Meta_Manage`
* `Gloc_Thing_Meta_Record`

So, go ahead and create the necessary files. We'll go in the same order as we did in defining the classes for our [main entity](Standalone-Define-Entity-Query-Manage-Classes), which should make things super clear conceptually.

## Define the Meta Manage Class

The Meta Manage class defines a table to store meta-data information which is always in a [standard format](Standalone-Geko-Framework-Database-Schema#meta-data-tables) (same set of fields).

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

## Define the Meta Query Class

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

## Define the Meta Entity Class


```php
<?php

//
class Gloc_Thing_Meta extends Geko_App_Entity
{
	
	protected $_sEntityIdVarName = 'id';
	
	
	
}
```

## Define the Meta Record Class


```php
<?php

// this is a Geko_Entity_Record → Geko_Delegate
class Gloc_Thing_Meta_Record extends Geko_App_Meta_Delegate_Record
{



}
```

<table><tr><td>
<b>Previous Topic:</b> [[6. Metadata Handling|Standalone-Metadata-Handling]]
</td><td>
<b>Next Topic:</b> [[6.2. Create Linkages to the Main Entity|Standalone-Create-Linkages-to-the-Main-Entity]]
</td></tr></table>
