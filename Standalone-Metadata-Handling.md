[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Define Entity Meta Related Classes

* `Gloc_Egg_Contact_Meta`
* `Gloc_Egg_Contact_Meta_Query`
* `Gloc_Egg_Contact_Meta_Manage`
* `Gloc_Egg_Contact_Meta_Record`


```php
<?php

//
class Gloc_Egg_Contact_Meta_Manage extends Geko_App_Entity_Manage
{
	
	
	protected $_sEntityIdVarName = 'id';
	
	
	//
	public function start() {
		
		parent::start();
		
		$oDb = Geko_App::get( 'db' );
		
		$oSqlTable = new Geko_Sql_Table( $oDb );
		$oSqlTable
			->create( '##pfx##contact_meta', 'ctm' )
			->fieldBigInt( 'id', array( 'unsgnd', 'notnull', 'autoinc', 'prky' ) )
			->fieldBigInt( 'contact_id', array( 'unsgnd', 'notnull' ) )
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

class Gloc_Egg_Contact_Meta_Query extends Geko_App_Entity_Query
{
	
	protected $_bUseManageQuery = TRUE;
	
	
	//
	public function modifyQuery( $oQuery, $aParams ) {
		
		// apply super-class manipulations
		$oQuery = parent::modifyQuery( $oQuery, $aParams );
		
		
		$oQuery
			
			->field( 'mk.slug', 'meta_key' )
			
			->joinLeft( '##pfx##meta_key', 'mk' )
				->on( 'mk.id = ctm.meta_key_id' )
			
		;
		
		
		//// filters
		
		//
		if ( $mContactId = $aParams[ 'contact_id' ] ) {
			$oQuery->where( 'ctm.contact_id * ($)', $mContactId );
		}
		
		
		return $oQuery;
	}

}
```

```php
<?php

//
class Gloc_Egg_Contact_Meta extends Geko_App_Entity
{
	
	protected $_sEntityIdVarName = 'id';
	
	
	
}
```

```php
<?php

// this is a Geko_Delegate
class Gloc_Egg_Contact_Meta_Record extends Gloc_Egg_Meta_Delegate_Record
{



}
```


