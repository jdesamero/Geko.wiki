| <a href="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_data.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/parted_collection_data.png" width="800" /></a> |
| :---: |
| __Sample Data for an Entity with Sub-Entities__ |

```javascript
var oThings = new Tmpl.Thing.Listing.Collection( oParams.things );
var oThingSubs = new Tmpl.Thing.Sub.Collection( oParams.thing_subs );
			
// generates a "parted" collection with the following methods:
// setThingSubPart(), getThingSubPart(), destroyThingSubPart()
var oThingSubsParted = oThingSubs.createParted( 'ThingSub', {
	'thing_id': 0
} );
```

```javascript
var oThingSubs = oThingSubsParted.setThingSubPart( 6 );
```

```javascript
var oThingSubs = oThingSubsParted.getThingSubPart( 6 );
```

```javascript
oThingSubsParted.destroyThingSubPart( 6 );
```

