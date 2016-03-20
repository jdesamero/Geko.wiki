[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Define Entity/Query/Manage Classes](Standalone-Define-Entity-Query-Manage-Classes)

## Add Dummy Data

To make use of the Query class we defined, let's manually populate the `{pfx}thing` database table with some dummy values before proceeding with the next series of actions.

| `id` | `name` | `label` | `description` | `thing_type` | `date_created` | `date_modified` |
| --- |  --- |  --- |  --- |  --- |  --- | --- |
| `1` |  `apple` | `Apple` | `I am a fruit.` | `fruit` | `2016-02-04 10:36:29` | `2016-02-04 10:36:29` |
| `2` |  `beef_jerky` | `Beef Jerky` | `I am a meat snack.` | `meat` | `2016-02-04 14:36:41` | `2016-02-04 14:36:41` |
| `3` |  `cinnamon_rolls` | `Cinnamon Rolls` | `I am a gooey pastry.` | `pastry` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |
| `4` |  `banana` | `Banana` | `I am a fruit too.` | `fruit` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |

Once we have some dummy data in place, we should be able to work with the query class. To test it, we'll use it within a [layout class](Standalone-Create-a-Page). As mentioned in an earlier section, the query object can be treated as an array, as it implements `Iterator`, `ArrayAccess`, and `Countable`.

## Get the Number of Retrieved Entities

The next step is to create an instance of `Gloc_Thing_Query`. Let's keep it simple and obtain the number of entities retrieved by using the `count()` function.

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	
	public function echoContent() {
		
		$aThing = new Gloc_Thing_Query();
		
		// with the dummy data above, the result is:
		// 4
		echo count( $aThing );
	}

}

```

> **Tip:** The layout class above resolves to `http://<your-app-domain>/thing/` or `http://<your-app-domain>/<sub-directory>/thing/`, depending on how your project is set up. See the [Create a Page Section](Standalone-Create-a-Page) for more details.

## Iterate the Query Entities

We can then iterate the query object which then yields the individual entities.

> **Tip:** Notice that we can call a bunch of `get*()` methods on the entity, yet we haven't actually defined those methods. For more detailed discussion on how this works, see the [Entity Object Methods Section](Class-Reference-Entity-Object-Methods#get-methods).

**Example:**

```php
<?php
...

$aThing = new Gloc_Thing_Query();

foreach ( $aThing as $oThing ) {
	
	printf(
		'%d: %s - %s<br />',
		$oThing->getId(),
		$oThing->getName(),
		$oThing->getLabel()
	);
	
}

...
```

> **Tip:** The code above is being run in the [`echoContent()`](Standalone-Define-Query-Class#get-the-number-of-retrieved-entities) method of `Tmpl_Thing`.

**Result:**

```html
1: apple - Apple<br />
2: beef_jerky - Beef Jerky<br />
3: cinnamon_rolls - Cinnamon Rolls<br />
4: banana - Banana<br />
```

## Customize the Query

Let's now revisit the `Gloc_Thing_Query` class and see what it actually does. An instance of `Geko_App_Entity_Query` has a [`Geko_Sql_Select`](Class-Reference-SQL-Query-Builder#geko_sql_select-class) property, which can be mutated by implementing the `modifyQuery()` method in `Gloc_Thing_Query`.

```php
<?php
...

public function modifyQuery( $oQuery, $aParams ) {
	
	$oQuery = parent::modifyQuery( $oQuery, $aParams );
	
	// manipulate $oQuery here
	...
	
	return $oQuery;
}
...

```

Since we set the property `$_bUseManageQuery` as `TRUE`, this basically tells the class to use the `Geko_Sql_Table` defined in `Gloc_Thing_Manage` and create a `Geko_Sql_Select` out of it.

```php
<?php

class Gloc_Thing_Query extends Geko_App_Entity_Query
{
	
	protected $_bUseManageQuery = TRUE;
	
	public function modifyQuery( $oQuery, $aParams ) {
		
		$oQuery = parent::modifyQuery( $oQuery, $aParams );
		
		if ( $sThingCat = trim( $aParams[ 'thing_type' ] ) ) {
			$oQuery->where( 't.thing_type = ?', $sThingCat );			
		}
		
		return $oQuery;
	}
	
}

```

> **Tip:** The `t` alias was defined in the `Gloc_Thing_Manage` class.
> 
> ```php
> <?php
> ...
>
> $oSqlTable
>	->create( '##pfx##thing', 't' )
> ...
>
> ```

For a more detailed explanation of the `modifyQuery()`method, please see the [Entity Query Methods Section](Class-Reference-Query-Object-Methods#modifyquery-method).

## Supply Parameters to the Constructor

After setting up the query above, we can now supply parameters to the constructor that will allow us to filter results based on `thing_type`.

**Example:**

```php
<?php
...

// can be "meat" or "pastry" as well
$sThingType = 'fruit';

$aThing = new Gloc_Thing_Query( array(
	'thing_type' => $sThingType
) );

foreach ( ... ) {
...

```

> **Tip:** The code above is being run in the [`echoContent()`](Standalone-Define-Query-Class#get-the-number-of-retrieved-entities) method of `Tmpl_Thing`.

**Result:**

```html
1: apple - Apple<br />
4: banana - Banana<br />
```


> **Tip:** If `$_bUseManageQuery` is not defined, then `$oQuery` needs to be defined with the appropriate clauses.
>
> ```php
> <?php
> ...
> 
> public function modifyQuery( $oQuery, $aParams ) {
> 	
> 	$oQuery = parent::modifyQuery( $oQuery, $aParams );
> 	
> 	$oQuery
> 		->field( 't.id' )
> 		->field( 't.name' )
> 		->field( 't.label' )
> 		...
> 		->from( '##pfx##thing', 't' )
> 	;
> 	
> 	return $oQuery;
> }
> ...
> 
> ```

<table><tr><td>
<b>Previous Topic:</b> [[2.1. Define a Manage Class|Standalone-Define-a-Manage-Class]]
</td><td>
<b>Next Topic:</b> [[2.3. Define an Entity Class|Standalone-Define-an-Entity-Class]]
</td></tr></table>

