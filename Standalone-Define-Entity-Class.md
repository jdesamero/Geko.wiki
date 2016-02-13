[Main](/jdesamero/Geko/wiki) → [[Standalone Development]] → [Define Entity/Query/Manage Classes](Standalone Define Entity Query Manage Classes)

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
