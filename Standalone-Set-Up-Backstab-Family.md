[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

> **Tip:** The [`Backstab` Javascript library](https://github.com/jdesamero/Backstab) provides enhancements to the [`backbone.js` Framework](http://backbonejs.org/).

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

<table><tr><td>
<b>Previous Topic:</b> [[4.1. Set Up Javascript File and Add to register.xml|Standalone-Set-Up-Javascript-File-and-Add-to-register.xml]]
</td><td>
<b>Next Topic:</b> [[4.3. Handle Form Submission|Standalone-Handle-Form-Submission]]
</td></tr></table>
