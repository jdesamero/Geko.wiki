[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity and Query Classes](Class-Reference-Entity-and-Query)

## Class Hierarchy

Both Wordpress and Standalone Geko Framework development utilizes the entity query classes `Geko_Wp_Entity_Query` and `Geko_App_Entity_Query` respectively, which both ultimately inherits from `Geko_Entity_Query`.

| Class | Description | Path |
| --- | --- | --- |
| `Geko_Entity_Query` | Super Class | `.../geko_core/library/Geko/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_Wp_Entity_Query` | Wordpress Sub-class | `.../geko_core/library/Geko/Wp/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | Wordpress Concrete Class | `.../<wordpress-theme-folder>/includes/library/Gloc/*/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_App_Entity_Query` | Standalone Sub-class | `.../geko_core/library/Geko/App/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | Standalone Concrete Class | `.../<standalone-project-folder>/public/library/Gloc/*/Query.php` |

## Hypothetical Scenario

For illustrative purposes, we'll be working with a hypothetical concrete instance of `Gloc_Thing_Query` (this could either be Wordpress or Standalone, it doesn't matter). It will also have the following dummy data associated with it:

| `id` | `name` | `label` | `description` | `thing_type` | `date_created` | `date_modified` |
| --- |  --- |  --- |  --- |  --- |  --- | --- |
| `1` |  `apple` | `Apple` | `I am a fruit.` | `fruit` | `2016-02-04 10:36:29` | `2016-02-04 10:36:29` |
| `2` |  `beef_jerky` | `Beef Jerky` | `I am a meat snack.` | `meat` | `2016-02-04 14:36:41` | `2016-02-04 14:36:41` |
| `3` |  `cinnamon_rolls` | `Cinnamon Rolls` | `I am a gooey pastry.` | `pastry` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |
| `4` |  `banana` | `Banana` | `I am a fruit too.` | `fruit` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |

## Accessor Methods

These methods are used to get data from the `Geko_Entity_Query` instance.

### `gather*()` Methods

The `gather*()` [overloaded methods](Geko-Framework-Features#method-overloading) allows us to obtain individual values from the entities in a query object and put them together into an array. The `Geko_Entity_Query` implements the `__call()` magic method to handle non-existent method calls that begin with "gather". The trailing value (which must be camel-cased) is then checked for corresponding values in the entity.

For more information on how values are retrieved, please see the [Entity Object Methods Section](Class-Reference-Entity-Object-Methods#get-methods).

**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

// "Id" is inflected to "id"
$aIds = $aItemTypes->gatherId();

// "ThingType" is inflected to "thing_type"
$aTypes = $aItemTypes->gatherThingType();

```

**Result:**

```
// value of $aIds
Array (
    [0] => 1
    [1] => 2
    [2] => 3
    [3] => 4
)

// value of $aTypes
Array (
    [0] => fruit
    [1] => meat
    [2] => pastry
    [3] => fruit
)
```

### `gather()` Method

The `gather()` method is a concrete method that can take string argument that contains [placeholders](Geko-Framework-Features#placeholders). The placeholders in the string are evaluated an the results are gathered into an array.

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sOutputFormat` | String | A string containing valid placeholders. | `##Id##: ##Name## (##TypeThing##)` |

**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

// This does the same thing as above
$aData = $aItemTypes->gather( '##Id##: ##Name## (##TypeThing##)' );

```
**Result:**

```
// value of $aData
Array (
    [0] => 1: apple (fruit)
    [1] => 2: beef_jerky (meat)
    [2] => 3: cinnamon_rolls (pastry)
    [3] => 4: banana (fruit)
)
```

You can also provide as an argument, an associative array with one member. The key is a string with placeholders, which will be used as the key in the gathered array. The value is also string with placeholders which in turn is used as the value. This essentially allows us to easily create a key/value pair hash out of a result set.

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aKeyValueFormat` | Array | An associative array with a single key/value pair member. | `array( '##Name##' => '##Id##' )` |

**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

// This does the same thing as above
$aData = $aItemTypes->gather( array( '##Name##' => '##Id##' ) );

```
**Result:**

```
// value of $aData
Array (
    [apple] => 1
    [beef_jerky] => 2
    [cinnamon_rolls] => 3
    [banana] => 4
)
```

### `implode*()` Methods

The `implode*()` [overloaded methods](Geko-Framework-Features#method-overloading) are essentially a counterpart of the `gather*()` methods, but instead of returning an array, the results are imploded into a string. It takes an optional string argument which is the delimiter of the imploded string.

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$sDelimiter` | String (optional) | Delimiter used to implode results. If not specified, the default delimiter is a comma followed by space (`, `). | ` | `, ` : `, etc. |

**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

$sDefaultDelimiter = $aThings->implodeId();

$sCustomDelimiter = $aThings->implodeThingType( ' | ' );

```

**Result:**

```
// value of $sDefaultDelimiter 
1, 2, 3, 4

// value of $sCustomDelimiter 
fruit | meat | pastry | fruit

```

### `implode()` Method

The `implode()` method is the counterpart of the `gather()` method, with the results being imploded into a string rather than being returned as an array.

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$mFormat` | String or Array (required) | At a minimum, a string with valid placeholders must be specified. To specify a custom delimiter, you need to provide an array with two elements: `array( $sPlaceholder, $sDelimiter )` | `##Id##` or `array( '##Id##', ' | ' )` |


**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

$sDefaultDelimiter = $aThings->implode( '##Id##' );

$sCustomDelimiter = $aThings->implode( array( '##Id##', ' | ' ) );

$sComplexImploded = $aThings->implode( array( '<span class="##ThingType##">##Label##</span>', ' | ' ) );

```

**Result:**

```
// value of $sDefaultDelimiter
1, 2, 3, 4

// value of $sCustomDelimiter
1 | 2 | 3 | 4

// value of $sComplexImploded 
<span class="fruit">Apple</span> | <span class="meat">Beef Jerky</span> | <span class="pastry">Cinnamon Rolls</span> | <span class="fruit">Banana</span>

```

### `get*From*()` Methods

The `get*From*()` [overloaded methods](Geko-Framework-Features#method-overloading) allow us to convert a field value from a result set to some other equivalent value. This typically involves working with result sets that have both unique numerical ids and unique string keys such as slugs. The `get*From*()` method takes the form of `get[FieldResult]From[FieldToConvert]` and the argument provided is the argument that needs to be converted.

**Example:**

```php
<?php

$aThings = new Gloc_Thing_Query();

$iId = intval( $aThings->getIdFromName( 'beef_jerky' ) );
$sName = $aThings->getNameFromId( 2 )

```

**Result:**

```
// value of $iId
2

// value of $sName
beef_jerky

```


## Hook Methods

There are a number of hook methods we can implement in the concrete class to allow us to add our own custom functionality.

### `modifyQuery()` Method

Implementing the `modifyQuery()` hook method allows us to manipulate the `Geko_Sql_Select` object contained in the entity query class.

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oQuery` | `Geko_Sql_Select` (required) | SQL query object which we can manipulate |  |
| `$aParams` | Array (required) | Associative array of parameters passed to the constructor of the `Geko_Entity_Query` object | `array( 'foo' => ... )` |

The current state of `$oQuery` is determined when the `Geko_Entity_Query` object is first initialize. If the `$_bUseManageQuery` property is set to `TRUE`, the setup of `$oQuery` is derived from the `Geko_Sql_Table` defined in the corresponding `Geko_Entity_Manage` class.

On the other hand, if the `$_bUseManageQuery` property is set to `FALSE` (which is default), then `$oQuery` is essentially empty and must be set up with the various "field", "from", "join", etc. clauses.