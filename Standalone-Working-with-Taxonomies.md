[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Introduction

The Geko Framework provides taxonomy functionality that allows you to define relationships such enumerations, categories, tags, etc. in a standardized manner, rather than creating a bunch of ad-hoc classes (and hence database tables) that can pollute your database. There are two classes that handle this:

1. `Geko_App_Taxonomy` which defines the taxonomy
2. `Geko_App_Taxonomy_Item` which defines the items that belong to the taxonomy

## Sample Taxonomy and Taxonomy Item Data

Before we begin, let's manually populate the `{pfx}taxonomy` and `{pfx}taxonomy_item` database tables with some dummy values before proceeding with the next series of actions. For more information about the table schema, please see the [database schema documentation](Standalone-Geko-Framework-Database-Schema#pfxtaxonomy-and-pfxtaxonomy_item-table).

**Sample `{pfx}taxonomy` Table Data:**

| `id` | `label` | `slug` | `rel_type_id` | `lang_id` | `is_system` |
| --- |  --- |  --- |  --- |  --- |  --- |
| `1` |  `Fruits` | `fruit` | `13` | `NULL` | `NULL` |
| `2` |  `Vegetables` | `vegetable` | `13` | `NULL` | `NULL` |

**Sample `{pfx}taxonomy_item` Table Data:**

| `id` | `taxonomy_id` | `label` | `slug` | `value` | `parent_id` |
| --- |  --- |  --- |  --- |  --- |  --- |
| `1` | `1` |  `Apple` | `apple` | `101` | `NULL` |
| `2` | `1` |  `Blood Orange` | `blood_orange` | `102` | `NULL` |
| `3` | `1` |  `Cherry` | `cherry` | `103` | `NULL` |
| `4` | `2` |  `Cabbage` | `cabbage` | `101` | `NULL` |
| `5` | `2` |  `Spinach` | `spinach` | `102` | `NULL` |
| `6` | `2` |  `Asparagus` | `asparagus` | `103` | `NULL` |
| `7` | `2` |  `Broccoli` | `broccoli` | `104` | `NULL` |

**Sample `{pfx}entity_type` Table Data:**

| `id` | `name` | `slug` | `description` |
| --- |  --- |  --- |  --- |
| ... | ... | ... | ... |
| `13` | `Thing` | `thing` | `NULL` |

## Get a Taxonomy's Items

Instead of manually querying for taxonomy items (e.g. `new Geko_App_Taxonomy_Query( array( 'taxonomy_id' => ... ) )`), we can use the `Geko_App_Taxonomy::getItems()` static method. We can provide either the `slug` or `id` of the taxonomy we want to retrieve. All taxonomy items are cached, so repeated calls to the `getItems()` method should have no additional performance penalties.

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{

	public function echoContent() {
		
		$aVegs = Geko_App_Taxonomy::getItems( 'vegetable' );		// use taxonomy slug

		// $aVegs is an instance of Geko_App_Taxonomy_Item_Query, which has
		// taxonomy items with id 4 to 7

		$aVegs2 = Geko_App_Taxonomy::getItems( 2 );					// use taxonomy id
		
		// so $aVegs === $aVegs2
	}

}

```

## Iterate Taxonomy Items

The `Geko_App_Taxonomy_Item_Query` class is a sub-class of [`Geko_Entity_Query`](Standalone-Define-a-Query-Class). As such, we can iterate it just like a regular array to generate the necessary markup.

```php
<?php
...

$aVegs = Geko_App_Taxonomy::getItems( 'vegetable' );

?>
<select id="vegetables">
	<option value="">- Select a Vegetable -</option>
	<?php foreach( $aVegs as $oVeg ): ?>
		<option value="<?php $oVeg->echoValue(); ?>"><?php $oVeg->echoLabel(); ?></option>
	<?php endforeach; ?>
</select>
<?php

...
```

**Result:**

```html
<select id="vegetables">
	<option value="">- Select a Vegetable -</option>
	<option value="101">Cabbage</option>
	<option value="102">Spinach</option>
	<option value="103">Asparagus</option>
	<option value="104">Broccoli</option>
</select>
```

## Create Hashes Using the `gather()` Method

You can easily create key/value pair hashes out of the taxonomy items using the [`gather()` method](Class-Reference-Query-Object-Methods#gather-method).

```php
<?php
...

$aVegs = Geko_App_Taxonomy::getItems( 'vegetable' );

$aValueLabel = $aVegs->gather( array( '##Value##' => '##Label##' ) );
$aSlugId = $aVegs->gather( array( '##Slug##' => '##Id##' ) );

```

**Result:**

```html

// value of $aValueLabel
Array (
	[101] => Cabbage
	[102] => Spinach
	[103] => Asparagus
	[104] => Broccoli
)

// value of $aSlugId
Array (
	[cabbage] => 4
	[spinach] => 5
	[asparagus] => 6
	[broccoli] => 7
)

```

## Converting Field Values Using `get*From*()` Methods

We can also make use of the [ `get*From*()` methods](Class-Reference-Query-Object-Methods#getfrom-methods) to convert certain unique item values to some other equivalent value (e.g. numerical index to string key and vice-versa). For instance, we may have the `slug` of a taxonomy item, and we may want to get it's equivalent `value` or `id`, we can do the following:

```php
<?php

$aVegs = Geko_App_Taxonomy::getItems( 'vegetable' );

echo $aVegs->getValueFromSlug( 'spinach' );			// 102
echo $aVegs->getIdFromSlug( 'spinach' );			// 5

echo $aVegs->getSlugFromValue( 102 );				// "spinach"
echo $aVegs->getSlugFromId( 5 );					// "spinach"

```

<table><tr><td>
<b>Previous Topic:</b> [[6.3. Confirm Metadata is Being Saved|Standalone-Confirm-Metadata-is-Being-Saved]]
</td></tr></table>