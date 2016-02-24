[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Goal

The goal of this tutorial is to understand the relationship between Entity, Entity Query, and Entity Manage classes, which [related classes](Geko-Framework-Features#related-classes) that work in concert with each other. These classes provide a consistent, object-oriented way to work with data, resulting in code that is cleaner and easy to maintain.

Let's create a hypothetical entity called `Thing`. We would define the following classes:

| Class | Super Class | Description |
| --- | --- | --- |
| [`Gloc_Thing`](Standalone-Define-an-Entity-Class) | `Geko_App_Entity` | We can think of this as a "model", containing data fields and attributes. |
| [`Gloc_Thing_Query`](Standalone-Define-a-Query-Class) | `Geko_App_Entity_Query` | This is a collection of models, which implements `Iterator`, `ArrayAccess`, and `Countable`, so this can be treated like an array.
| [`Gloc_Thing_Manage`](Standalone-Define-a-Manage-Class) | `Geko_App_Entity_Manage` | This is a singleton class, responsible for initializing the table schema |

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

Now that the files are created, we're going to add functionality to each class to make them more useful. In their current form, the class files above will not do much. We'll need to go through the following steps:

1. Define the table schema in the [`Entity Manage Class`](Standalone-Define-a-Manage-Class). Once defined, this will instantiate the table if it doesn't exist. The defined table schema also provides a default query object that is used in the `Entity Query Class`.

2. As useful the default query object is, it needs to be be further customized in the [`Entity Query Class`](Standalone-Define-a-Query-Class) so that query parameters can be passed to it.

3. Add some minor modifications to the [`Entity Class`](Standalone-Define-an-Entity-Class), so that we can access individual entities directly (e.g. by id), without having to use the `Entity Query Class`.

4. Finally, we'll dynamically instantiate classes using the `new*()` [overloaded methods](Geko Framework Features#method-overloading) in a Layout Class, as this offers greater flexibility, rather than using straight-up class names.

## Troubleshooting

(Content to come...)

<table><tr><td>
<b>Previous Topic:</b> [[1. Create a Page|Standalone-Create-a-Page]]
</td><td>
<b>Next Topic:</b> [[2.1. Define a Manage Class|Standalone-Define-a-Manage-Class]]
</td></tr></table>
