[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

```javascript
...
var scripts = Geko.Params.script;

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	
	script: scripts,
	name: 'thing',
	
	collection: false,
		
	listView: false
		
} ) );

Tmpl.setNamespace( 'Thing', {
...

```

To review, see the [previous section](Standalone-Display-and-Populate-a-Form#display-a-form). Not the container element `<div id="thing_form_container" ...>...</div>`.

```javascript
...
run: function( oParams ) {

	var eThingForm = $( '#thing_form_container' );
	
	var oDetailsModel = new Tmpl.Thing.Details.Model();
	
	var oDetailsView = new Tmpl.Thing.Details.ItemView( {
		el: eThingForm,
		model: oDetailsModel
	} );

}
...
```

