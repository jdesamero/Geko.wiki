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

Now that the files are created, we're going to add functionality to each class to make them more useful. In their current form, the class files above will not do much.

* [`Entity Manage Class`](Standalone Define Manage Class)
* [`Entity Query Class`](Standalone Define Query Class)
* [`Entity Class`](Standalone Define Entity Class)

## Troubleshooting


