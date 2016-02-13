[Main](/jdesamero/Geko/wiki) → [[Standalone Development]] → [Define Entity/Query/Manage Classes](Standalone Define Entity Query Manage Classes)

We can set things up so that we can access individual entities by "id" (usually a unique numerical identified), and sometimes by a unique key value, referred to as a "slug".

First, we need to modify the `Gloc_Thing_Query` class so that it can accept a few other parameters, namely `id` and `name`.

```php
<?php

class Gloc_Thing_Query extends Geko_App_Entity_Query
{

	public function modifyQuery( $oQuery, $aParams ) {
		...

		//
		if ( $iId = intval( $aParams[ 'id' ] ) ) {
			$oQuery->where( 't.id = ?', $iId );			
		}

		//
		if ( $sName = trim( $aParams[ 'name' ] ) ) {
			$oQuery->where( 't.name = ?', $sName );			
		}
		...
	}

}

```

**Example:**

```php
<?php
...

$oPastry = new Gloc_Thing( 3 );

printf(
	'%d: %s - %s<br />',
	$oPastry->getId(),
	$oPastry->getName(),
	$oPastry->getLabel()
);


$oMeat = new Gloc_Thing( 'beef_jerky' );

printf(
	'%d: %s - %s<br />',
	$oMeat->getId(),
	$oMeat->getName(),
	$oMeat->getLabel()
);

```

**Result:**

```html
3: cinnamon_rolls - Cinnamon Rolls<br />
2: beef_jerky - Beef Jerky<br />
```
