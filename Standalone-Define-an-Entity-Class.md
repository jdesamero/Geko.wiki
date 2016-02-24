[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Define Entity/Query/Manage Classes](Standalone-Define-Entity-Query-Manage-Classes)

## Retrieve Individual Entities Based on "id" or "slug"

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

Next, we now modify the `Gloc_Thing` class and define the `$_sEntityIdVarName` and `$_sEntitySlugVarName` properties. The values must match the parameter keys defined in `Gloc_Thing_Query::modifyQuery()`.

```php
<?php

class Gloc_Thing extends Geko_App_Entity
{
	
	protected $_sEntityIdVarName = 'id';
	protected $_sEntitySlugVarName = 'name';
	
	
}

```

We can now instantiate `Gloc_Thing` directly, and we can supply either an "id" or "slug". If the supplied argument is numeric, then it is treated as an "id" and supplied to the query, otherwise it is treated as a "slug".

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

> **Tip:** The code above is being run in the [`echoContent()`](Standalone-Define-Query-Class#get-the-number-of-retrieved-entities) method of `Tmpl_Thing`.

<!--- -->

> **Tip:** The `get*()` methods above are not concrete method implementation, but are instead resolved dynamically. For more information, see the [Entity Object Methods Section](Class-Reference-Entity-Object-Methods#get-methods).

**Result:**

```html
3: cinnamon_rolls - Cinnamon Rolls<br />
2: beef_jerky - Beef Jerky<br />
```

## Implement Convenience Methods

Take advantage of the `Gloc_Thing` class and implement convenience methods that encapsulates functionality for easy re-use and consistency.

```php
<?php

//
class Gloc_Thing extends Geko_App_Entity
{
	...
	
	public function getLink() {
		
		return sprintf(
			'<a href="http://somedomain.com/%s/">%s</a>',
			$this->getName(),
			$this->getLabel()
		);
	}
	...

}

```

**Example:**

```php
<?php

$oMeat = new Gloc_Thing( 'beef_jerky' );

$sLink = $oMeat->getLink();

```

> **Tip:** The code above is being run in the [`echoContent()`](Standalone-Define-Query-Class#get-the-number-of-retrieved-entities) method of `Tmpl_Thing`.

**Result:**

```
// value of $sLink
<a href="http://somedomain.com/beef_jerky/">Beef Jerky</a>
```

## Call `echo*()` Methods

Simply change your method calls from `get*()` to `echo*()` and the values will be output directly, saving you from having to write `echo $oMeat->getLink()` (which can be simply written as `$oMeat->echoLink()`).

**Example:**

```php
<?php
...

public function echoContent() {

	$oMeat = new Gloc_Thing( 'beef_jerky' );
	...

	?>
	<p class="<?php $oMeat->echoThingType(); ?>">
		<?php $oMeat->echoLink(); ?>
	</p>
	<?php

	...
}

```

> **Tip:** The code above is a method of [`Tmpl_Thing`](Standalone-Define-Query-Class#get-the-number-of-retrieved-entities).

<!--- -->

> **Tip:** The `echo*()` methods above are not concrete method implementation, but are instead resolved dynamically. For more information, see the [Entity Object Methods Section](Class-Reference-Entity-Object-Methods#echo-methods).

**Result:**

```html
<p class="meat">
	<a href="http://somedomain.com/beef_jerky/">Beef Jerky</a>
</p>
```

<table><tr><td>
<b>Previous Topic:</b> [[2.2. Define a Query Class|Standalone-Define-a-Query-Class]]
</td><td>
<b>Next Topic:</b> [[2.4. Use `new*()` Method in a Layout Class|Standalone-Use-new*()-Method-in-a-Layout Class]]
</td></tr></table>
