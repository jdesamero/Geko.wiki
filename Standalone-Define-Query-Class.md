[Main](/jdesamero/Geko/wiki) → [[Standalone Development]] → [Define Entity/Query/Manage Classes](Standalone Define Entity Query Manage Classes)

> **Important:** Please manually populate the database table with some dummy values before proceeding with the next series of actions.

| `id` | `name` | `label` | `description` | `thing_type` | `date_created` | `date_modified` |
| --- |  --- |  --- |  --- |  --- |  --- | --- |
| `1` |  `apple` | `Apple` | `I am a fruit.` | `fruit` | `2016-02-04 10:36:29` | `2016-02-04 10:36:29` |
| `2` |  `beef_jerky` | `Beef Jerky` | `I am a meat snack.` | `meat` | `2016-02-04 14:36:41` | `2016-02-04 14:36:41` |
| `3` |  `cinnamon_rolls` | `Cinnamon Rolls` | `I am a gooey pastry.` | `pastry` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |
| `4` |  `banana` | `Banana` | `I am a fruit too.` | `fruit` | `2016-02-03 16:37:00` | `2016-02-03 16:37:00` |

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

**Next:** Let's add more functionality to the [Entity Class](Standalone Define Entity Class).