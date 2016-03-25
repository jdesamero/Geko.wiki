[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

Meta-data handling on the Geko Framework is accomplished by defining related classes ([Entity/Query](Class-Reference-Entity-and-Query#standalone-deployment)/[Manage](Class-Reference-Standalone-Management)/[Record](Class-Reference-Entity-Record)) for meta-data entities which is associated to a main entity.

A number of [plugin classes](Geko-Framework-Features#plugin-classes) acts as helpers to bind the meta-data entities to the main entity.

## `Geko_App_Meta_Plugin_Query` Class

The `Geko_App_Meta_Plugin_Query` class (sub-class of [`Geko_Entity_Query_Plugin`](Class-Reference-Entity-Query-Plugin)) implements a number of hook methods that queries the necessary meta-data records in conjunction with the main entity query.

* [`setupEntityQuery( ... )`](Class-Reference-Entity-Query-Plugin#setupentityquery-method) - The entity key is passed to the Main Query object
* [`setRawEntities( ... )`](Class-Reference-Entity-Query-Plugin#setrawentities-method) - Retrieves all metadata that corresponds to an **entire** query. This is pretty key as we only do one query for an entire result set, rather than for each record, which would be super inefficient.

## `Geko_App_Meta_Plugin_Entity` Class

The `Geko_App_Meta_Plugin_Entity` class (sub-class of [`Geko_Entity_Plugin`](Class-Reference-Entity-Plugin)) implements a number of hook methods that binds the meta-data items that correspond specifically to the entity.

* [`constructEnd( ... )`](Class-Reference-Entity-Plugin#constructend-method) - Assigns the set of meta-data that belongs to the entity.
* [`getRawMeta( ... )`](Class-Reference-Entity-Plugin#getrawmeta-method) - Retrieves metadata for a particular entity. Basically, we "subset" the results from `Geko_App_Meta_Plugin_Query::setRawEntities()`.

## `Geko_App_Meta_Plugin_Record` Class

The `Geko_App_Meta_Plugin_Record` class (sub-class of [`Geko_Entity_Record_Plugin`](Class-Reference-Entity-Record-Plugin)) implements a number of hook methods that handles the saving of meta-data. This is accomplished by determining the values that are not native to an entity, and it is then automatically assumed that this is a meta-data value.

* [`handleOtherValues( ... )`](Class-Reference-Entity-Record-Plugin#handleothervalues-method) - A hook method that handles values that **don't** match an entity's keys.
* [`beforeDelete( ... )`](Class-Reference-Entity-Record-Plugin#beforedelete-method) - Deletes the meta-data entries associated to an entity if the entity itself is destroyed
