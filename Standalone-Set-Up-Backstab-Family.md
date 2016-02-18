[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

## What is `backbone.js`/`Backstab`

The [`backbone.js` Framework](http://backbonejs.org/) provides structure to the client-side functionality of a web application. This essentially allows for the implementation of [MVC pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)-like behavior, which makes complex UI code a little more manageable.

The [`Backstab` library](https://github.com/jdesamero/Backstab) provides enhancements to the `backbone.js` Framework, with the goal of reducing any boilerplate code.

To understand how this works, let's cover the three main entities involved:

* **Model** - An object with properties, which can trigger events when modified.
* **Collection** - A container for a bunch of Model objects. Can also trigger events when it is mutated (e.g. Models are added or removed).
* **View** - This is essentially a DOM node in your web application. A View can subscribe to a Model or Collection's events so that it can manipulate itself accordingly.

The theory then is that you simply mutate your Model or Collection instances (and not the Views), and then the Views respond accordingly.

## Instantiate a "Family"

The `Backstab.family( ... )` method instantiates related Models, Collections, and Views in one fell swoop, saving time in having to declare them individually.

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

> **Tip:** The `Backstab.family()` method creates five related `Backstab` object constructors: `Model`, `Collection`, `ItemView`, `ListView`, and `FormView`. (For a working example, see the [Backstab Family demo](https://github.com/jdesamero/Backstab/blob/master/demo/crud4.html) in the [Backstab repository](https://github.com/jdesamero/Backstab/). For the purposes of this tutorial, we're only utilizing the `Model` and `Collection` classes.

The code above will set up `Tmpl.Thing.Details.Model` and `Tmpl.Thing.Details.ItemView` classes, which we will use in the `Tmpl.Thing.run()` method. We now do the following:

1. Use jQuery to get a reference to element `#thing_form_container` which is our form container (`eThingFormContainer`)
2. Create a new `Model` instance (`oDetailsModel`)
3. Create an `ItemView` instance (`oDetailsView`), supplied with `eThingFormContainer` and `oDetailsModel` as parameters

```javascript
...
run: function( oParams ) {

	var eThingFormContainer = $( '#thing_form_container' );
	
	var oDetailsModel = new Tmpl.Thing.Details.Model();
	
	var oDetailsView = new Tmpl.Thing.Details.ItemView( {
		el: eThingFormContainer,
		model: oDetailsModel
	} );

}
...
```

> **Tip:** The `<div id="thing_form_container" ...>...</div>` is set up in the [Display a Form Section](Standalone-Display-and-Populate-a-Form#display-a-form).


<table><tr><td>
<b>Previous Topic:</b> [[4.1. Set Up Javascript File and Add to register.xml|Standalone-Set-Up-Javascript-File-and-Add-to-register.xml]]
</td><td>
<b>Next Topic:</b> [[4.3. Handle Form Submission|Standalone-Handle-Form-Submission]]
</td></tr></table>
