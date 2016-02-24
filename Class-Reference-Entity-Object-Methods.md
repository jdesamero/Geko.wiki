[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity and Query Classes](Class-Reference-Entity-and-Query)

## Class Hierarchy

Both Wordpress and Standalone Geko Framework development utilizes the entity classes `Geko_Wp_Entity` and `Geko_App_Entity` respectively, which both ultimately inherits from `Geko_Entity`.

| Class | Description | Path |
| --- | --- | --- |
| `Geko_Entity` | Super Class | `.../geko_core/library/Geko/Entity.php` |
| &nbsp;&nbsp;&nbsp;`Geko_Wp_Entity` | Wordpress Sub-class | `.../geko_core/library/Geko/Wp/Entity.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*` | Wordpress Concrete Class | `.../<wordpress-theme-folder>/includes/library/Gloc/*.php` |
| &nbsp;&nbsp;&nbsp;`Geko_App_Entity` | Standalone Sub-class | `.../geko_core/library/Geko/App/Entity.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*` | Standalone Concrete Class | `.../<standalone-project-folder>/public/library/Gloc/*.php` |

## Hypothetical Scenario

For illustrative purposes, we'll be working with a hypothetical `Gloc_Thing` entities (this could either be Wordpress or Standalone, it doesn't matter) with following dummy data:

| `id` | `name` | `label` | `description` | `thing_type` | `date_created` | `date_modified` |
| --- |  --- |  --- |  --- |  --- |  --- | --- |
| `1` |  `apple` | `Apple` | `I am a fruit.` | `fruit` | `2016-02-04 10:36:29` | `2016-02-04 10:36:29` |
| `2` |  `beef_jerky` | `Beef Jerky` | `I am a meat snack.` | `meat` | `2016-02-04 14:36:41` | `2016-02-04 14:36:41` |
| `3` |  `cinnamon_rolls` | `Cinnamon Rolls` | `I am a gooey pastry.` | `pastry` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |
| `4` |  `banana` | `Banana` | `I am a fruit too.` | `fruit` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |

The entity with `id` 2 will reference a plain object that has the various data points as properties.

```
stdClass Object
(
    [id] => 2
    [name] => beef_jerky
    [label] => Beef Jerky
    [description] => I am a meat snack.
    [thing_type] => meat
    [date_created] => 2016-02-04 14:36:41
    [date_modified] => 2016-02-04 14:36:41
)
```

## Accessor Methods

These methods are used to get data from the `Geko_Entity_Query` instance. Method overloading is employed heavily to reduce the amount of boilerplate code that needs to be written.

### `get*()` Methods

The `get*()` [overloaded methods](Geko-Framework-Features#method-overloading) are used to retrieve the various data points that belong to an entity. Non-existent methods that begin with `get*()` are handled using the `__call()` magic method, and the trailing value (camel-cased) is used to retrieve meaningful information when possible.

#### Matching Properties

The camel-cased trailing value is inflected to lowercase and underscore format, so something like `FooBar` will be inflected to `foo_bar`. If a matching property is found, then that value is returned.

**Example:**

```php
<?php

// supplying "beef_jerky" to the constructor below will yield the same results
$oMeat = new Gloc_Thing( 2 );

$iId = $oMeat->getId();					// matches property "id"
$sLabel = $oMeat->getLabel();			// matches property "label"
$sType = $oMeat->getThingType();		// matches property "thing_type"

```

**Result:**

```
// value of $iId
2

// value of $sLabel
Beef Jerky

// value of $sType
meat
```

#### Matching `echo*()` Methods

Another condition that is checked for is the existence of a matching `echo*()` method. For instance, if a concrete method, such as `echoBazQuux()` is implemented for `Gloc_Thing` (assuming that the method outputs string data), the results are output buffered into a string and returned.

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{
	...

	public function echoBazQuux() {
		?>
		<span class="<?php $this->echoThingType(); ?>"><?php $this->echoLabel(); ?></span>
		<?php
	}
	...
}

```

```php
<?php

$oMeat = new Gloc_Thing( 2 );

$sSpan = $oMeat->getBazQuux();

```

**Result:**

```
// value of $sSpan
<span class="meat">Beef Jerky</span>
```

#### Date/Time Formatting

```php
<?php

$oMeat = new Gloc_Thing( 2 );

$oMeat->getDateTimeCreated( 'Y-m-d H:i:s' );
$oMeat->getDateTimeModified( 'Y-m-d H:i:s' );

$oMeat->getDateCreated( 'Y-m-d' );
$oMeat->getDateModified( 'Y-m-d' );

$oMeat->getTimeCreated( 'H:i:s' );
$oMeat->getTimeModified( 'H:i:s' );

```

### `echo*()` Methods

The `echo*()` [overloaded methods](Geko-Framework-Features#method-overloading) are the counterparts of `get*()` methods, so that instead of returning a value, the values are simply output directly or echoed.

The matching of properties work in the exact same way as with the `get*()` methods. This time around, we check for the existence of a concrete `get*()` method, and the contents of that are output directly.

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{
	...
	
	public function getTheName() {
		// get the "label", followed by "thing_type" enclosed name with parentheses "()"
		return sprintf( '%s (%s)', $this->getLabel(), $this->getThingType() );
	}
	...
}

```

**Example:**

```php
<?php

$oMeat = new Gloc_Thing( 2 );

$oMeat->echoId();
$oMeat->echoLabel();
$oMeat->echoThingType();

$oMeat->echoTheName();

```

**Result:**

```
// output of echoId()
2

// output of echoLabel()
Beef Jerky

// output of echoThingType()
meat

// output of echoTheName()
Beef Jerky (meat)

```

## Wordpress Specific Methods

### `inCategory()` Method

```php
<?php

$oPost->inCategory( 'some-slug' );
$oPost->inCategory( array( 'some-slug', 'other-slug' ) );

```

### `getCategories()` Method

```php
<?php

$oPost->getCategories();

```