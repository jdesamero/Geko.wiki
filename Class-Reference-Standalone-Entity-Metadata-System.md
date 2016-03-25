[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

Meta-data handling on the Geko Framework is accomplished by defining related classes ([Entity/Query](Class-Reference-Entity-and-Query#standalone-deployment)/[Manage](Class-Reference-Standalone-Management)/[Record](Class-Reference-Entity-Record)) for meta-data entities.

## `Geko_App_Meta_Plugin_Query` Plugin Class

The `Geko_App_Meta_Plugin_Query` class implements a number of hook methods that queries the necessary meta-data records in conjunction with the main entity query.

* `setupEntityQuery( ... )`
* `setRawEntities( ... )` - Retrieves all metadata that corresponds to an **entire** query. This is pretty key as we only do one query for an entire result set, rather than for each record, which would be super inefficient.


## `Geko_App_Meta_Plugin_Entity` Plugin Class

The `Geko_App_Meta_Plugin_Entity` class implements a number of hook methods that binds the meta-data items that correspond specifically to the entity.

* `constructEnd( ... )` - Retrieves metadata for a particular entity. Basically, we "subset" the results from `Geko_App_Meta_Plugin_Query::setRawEntities()`.
* `getRawMeta( ... )`


## `Geko_App_Meta_Plugin_Record` Plugin Class

The `Geko_App_Meta_Plugin_Record` class implements a number of hook methods that handles the saving of meta-data. This is accomplished by determining the values that are not native to an entity, and it is then automatically assumed that this is a meta-data value.

* `handleOtherValues( ... )` - A hook method that handles values that **don't** match an entity's keys.
* `beforeDelete( ... )`

## Foo Bar Baz

[Meta-data Table Schema](Standalone-Geko-Framework-Database-Schema#meta-data-tables)

* `Geko_App_Meta_Plugin_Query` (extends `Geko_Entity_Query_Plugin`)
* `Geko_App_Meta_Plugin_Entity` (extends `Geko_Entity_Plugin`)
* `Geko_App_Meta_Plugin_Record` (extends `Geko_Entity_Record_Plugin`)
