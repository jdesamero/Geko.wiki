The goal of this document is to explain how nested entities can be handled using the Backbone/Backstab.js Framework.

Instead of actually nesting collections within collections, we work with two collections separately. The idea is that the nested collection will have a field that associates it to the parent entity.

In the example below, there are two tables, `ne_thing` (entity) and `ne_thing_sub` (sub-entity). There is a one-is-to-many relationship between the two, where multiple _thing-subs_ can belong to a single _thing_. In the the example below, `thing_id` is the foreign key that associates the _thing-subs_ to the _thing_.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_data.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_data.png" width="800" /></a> |
| :---: |
| __Sample Data for an Entity with Sub-Entities__ |

From the data above, two separate collections are created: `oThings` and `oThingSubs`. To be able to utilize `oThingSubs` in a more meaningful way (i.e. associate the _thing-subs_ to it's corresponding _thing_, we can use `createParted()` method on the sub-collection.

The `createParted()` method returns an object that can be used to retrieve collections based on the foreign key of the parent entity. In the case of our example, this is `thing_id`.

The `createParted()` method takes two arguments, a camel-cased noun used that will generate `set*Part()`, `get*Part()`, and `destroy*Part()` methods. The second parameter is an object that defines which fields will be used to group elements together.

> Why go through the trouble of creating dynamically named, get/set/destroy methods? We do it for readability of the code, so that we know what types of entities we are working with.

> For the second parameter, use zero (`0`) to identify if the field is an integer, or an empty string (`''`) to identify this as a string. Multiple fields can be specified if groupings rely on more just one field.

```javascript
var oThings = new Tmpl.Thing.Listing.Collection( oParams.things );
var oThingSubs = new Tmpl.Thing.Sub.Collection( oParams.thing_subs );
			
// generates a "parted" collection with the following methods:
// setThingSubPart(), getThingSubPart(), destroyThingSubPart()
var oThingSubsParted = oThingSubs.createParted( 'ThingSub', {
	'thing_id': 0
} );
```

The `set*Part()` method initializes the subset collection and returns it. If there are no matching items found, then an empty collection is returned. This method should only get called once per subset.

```javascript
var oThingSubs = oThingSubsParted.setThingSubPart( 6 );
```

| <a href="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_subset.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_subset.png" width="600" /></a> |
| :---: |
| __Sample Data for an Entity with Sub-Entities__ |

The `get*Part()` method method retrieves a subset collection. This method can then be utilized multiple times within your code to obtain a particular subset.


```javascript
var oThingSubs = oThingSubsParted.getThingSubPart( 6 );
```

`destroy*Part()` method destroys the collection. Useful if you want to delete an entity and all it's subs.

```javascript
oThingSubsParted.destroyThingSubPart( 6 );
```
