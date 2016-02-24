[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

The goal of the Geko SQL Query builder classes is to provide an object oriented method of handling SQL queries, rather than working with SQL queries as raw text. The advantage is that it will be easier to re-use, manipulate, and override queries, especially when performing complex conditional logic.

| Class | Description |
| --- | --- |
| `Geko_Sql_Delete` | Generates `DELETE` statements |
| `Geko_Sql_Select` | Generates `SELECT` statements |
| `Geko_Sql_Table` | Generates `CREATE TABLE` statements |

> **Note:** For the examples below, it is assumed that the value of constant `GEKO_DB_TABLE_PREFIX` is `someapp_`.

## `Geko_Sql_Select` Class

**Example:**

```php
<?php
...

$sThingType = 'fruit';

$oQuery = new Geko_Sql_Select();
$oQuery
		
		->field( 't.id' )
		->field( 't.name' )
		->field( 't.label' )
		->field( 't.description' )
		->field( 't.thing_type' )
		->field( 't.date_created' )
		->field( 't.date_modified' )
		
		->from( '##pfx##thing', 't' )
		
		->where( 't.thing_type = ?', $sThingType )
;

echo strval( $oQuery );

```

**Result:**

```sql
SELECT			t.id,
				t.name,
				t.label,
				t.description,
				t.thing_type,
				t.date_created,
				t.date_modified

FROM			someapp_thing AS t

WHERE			(t.thing_type = 'fruit') 
```

## `Geko_Sql_Table` Class

**Example:**

```php
<?php
...

$oDb = Geko_App::get( 'db' );

$oSqlTable = new Geko_Sql_Table( $oDb );
$oSqlTable
	->create( '##pfx##thing', 't' )
	->fieldBigInt( 'id', array( 'unsgnd', 'notnull', 'autoinc', 'prky' ) )
	->fieldVarChar( 'name', array( 'size' => 256, 'unq' ) )
	->fieldLongText( 'label' )
	->fieldLongText( 'description' )
	->fieldVarChar( 'thing_type', array( 'size' => 255 ) )
	->fieldDateTime( 'date_created' )
	->fieldDateTime( 'date_modified' )
;

echo strval( $oSqlTable );

```

**Result:**

```sql
CREATE TABLE someapp_thing (
	id					BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
	name				VARCHAR(255),
	label				LONGTEXT,
	description			LONGTEXT,
	thing_type			VARCHAR(255),
	date_created		DATETIME,
	date_modified		DATETIME,
	PRIMARY KEY(id),
	UNIQUE KEY name(name)
);

```


### The `getSelect()` Method

The `getSelect()` method can be called on a `Geko_Sql_Table` object, which in turn yields `Geko_Sql_Select` object.

**Example:**

```php
<?php
...

$oSqlTable = new Geko_Sql_Table( $oDb );
...

$oQuery = $oSqlTable->getSelect();

```

**Result:**

```sql
SELECT			t.id,
				t.name,
				t.label,
				t.description,
				t.thing_type,
				t.date_created,
				t.date_modified
				
FROM			someapp_thing AS t
```

## `Geko_Sql_Delete` Class

(Content to come...)