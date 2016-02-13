[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

## Goal

The goal of this tutorial is to...

## Create Class Files

Create the following files in `.../<project-name>/public/library/Gloc/`

```
.../Gloc/
	Thing/
		Manage.php
		Query.php
	Thing.php
```

Add some boilerplate code for each file.

`.../Gloc/Thing.php`

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{


}

```

`.../Gloc/Thing/Query.php`

```php
<?php

class Gloc_Thing_Query extends Geko_App_Entity_Query
{
	
	protected $_bUseManageQuery = TRUE;
	
	
}

```

`.../Gloc/Thing/Manage.php`

```php
<?php

class Gloc_Thing_Manage extends Geko_App_Entity_Manage
{
	
}

```

## The Entity Manage Class

The classes above don't do much yet, so time to add some functionality. The first step is to define a database table schema in the `start()` method of the `Gloc_Thing_Manage` class (which is an instance of [`Geko_App_Entity_Manage`](Class Reference Standalone Management). The table schema is constructed by using a [`Geko_Sql_Table`](Class Reference SQL Query Builder#geko_sql_table-class) object, instead of a raw database query, which allows for greater flexibility. The information can then be used later on to query database records.

```php
<?php

class Gloc_Thing_Manage extends Geko_App_Entity_Manage
{
	
	public function start() {
		
		parent::start();
		
		$oDb = Geko_App::get( 'db' );
		
		// ##pfx## will be dynamically replaced by the value of the constant GEKO_DB_TABLE_PREFIX

		$oSqlTable = new Geko_Sql_Table( $oDb );
		$oSqlTable
			->create( '##pfx##thing', 'ac' )
			->fieldBigInt( 'id', array( 'unsgnd', 'notnull', 'autoinc', 'prky' ) )
			->fieldVarChar( 'name', array( 'size' => 256, 'unq' ) )
			->fieldLongText( 'label' )
			->fieldLongText( 'description' )
			->fieldDateTime( 'date_created' )
			->fieldDateTime( 'date_modified' )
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

By adding the code above to the `Gloc_Thing_Manage` class, the table `##pfx##thing` will be created in the database if it doesn't exist. But first, the `Gloc_Thing_Manage` class has to be initialized when the web application first loads. This can be done a number of ways, but the most succinct way is by defining a parameter when calling the `$oBoot->config()` method in the [`index.php`](Standalone index.php) file.

```php
<?php
...

$oBoot->config( array(
	...	
	'thing.mng' => TRUE
	
) )->init()->run();

```

> **Warning:** If the database already exists and the database schema has been modified, then the database will not be automatically updated. You must either delete the database, or update the existing database table manually.

<!--- -->

> **Tip:** The `##pfx##` value used in the database table name is a placeholder that is automatically replaced by the `GEKO_DB_TABLE_PREFIX` constant, defined in [`config.inc.php`](Standalone config.inc.php). So say the value of the prefix constant is `someapp_`, then the full table name above will be `someapp_thing`.

## The Entity Query Class

> **Important:** Please manually populate the database table with some dummy values before proceeding with the next series of actions.

| `id` | `name` | `label` | `description` | `date_created` | `date_modified` |
| --- |  --- |  --- |  --- |  --- |  --- | 
| `1` |  `apple` | `Apple` | `I am a fruit.` | `2016-02-04 10:36:29` | `2016-02-04 10:36:29` |
| `2` |  `beef_jerky` | `Beef Jerky` | `I am a meat snack.` | `2016-02-04 14:36:41` | `2016-02-04 14:36:41` |
| `3` |  `cinnamon_rolls` | `Cinnamon Rolls` | `I am a gooey pastry.` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |

[Create a Page](Standalone Create a Page)

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	
	public function echoContent() {
		
		$aThing = new Gloc_Thing_Query();
		
		// with the dummy data above, the result is:
		// 3
		echo count( $aThing );
	}

}

```

```php
<?php
...

$aThing = new Gloc_Thing_Query();

foreach ( $aThing as $oThing ) {
	printf( '%s - %s<br />', $oThing->getName(), $oThing->getLabel() );			
}

...
```


```html
apple - Apple<br />
beef_jerky - Beef Jerky<br />
cinnamon_rolls - Cinnamon Rolls<br />
```

## The Entity Class

## Troubleshooting


