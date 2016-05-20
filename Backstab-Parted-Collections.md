
```javascript
var oThings = new Tmpl.Thing.Listing.Collection( oParams.things );
var oThingSubs = new Tmpl.Thing.Sub.Collection( oParams.thing_subs );
			
// generates a "parted" collection with the following methods:
// setThingSubPart(), getThingSubPart(), destroyThingSubPart()
var oThingSubsParted = oThingSubs.createParted( 'ThingSub', {
	'thing_id': 0
} );
```