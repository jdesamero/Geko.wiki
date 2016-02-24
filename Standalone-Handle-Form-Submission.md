[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

We now define some functionality for the `ItemView`. We'll keep it simple and define a `submit` event for the form. In the code below, we define `itemView.extend.events`, with the key `submit form` and value `submit`. We also define `itemView.extend.submit` as a function that gets called when the event above is triggered.

> **Tip:** The `submit form` key above follows the format `<event> <css selector>`. For more information see the [`Backstab.View` Documentation](https://github.com/jdesamero/Backstab/blob/master/docs/Backstab.View.md).

```javascript
...

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	...
	collection: false,

	itemView: {
	
		extend: {
			
			events: {
				'submit form': 'submit'
			},
				
			submit: function( e ) {
				
				console.log( 'Form was submitted' );
					
				return false;
			}
		}
		
	},
		
	listView: false

} ) );
...

```

> **Tip:** The equivalent of the code above in plain vanilla jQuery is:
> ```javascript
> `$( #thing_form_container ).on( 'submit', function() { ... } )`.
> ```
> Why go through all the trouble? Things can get pretty messy quickly when things become more complicated, and the above will ultimately result in much more readable and easy to maintain code.

Click the `Save` button on the form (in `http://somedomain.com/thing/`) and you should see the result below in the Javascript console.

**Result:**

```
In Javascript Console:

> Form was submitted
```

<table><tr><td>
<b>Previous Topic:</b> [[4.2. Set Up Backstab Family|Standalone-Set-Up-Backstab-Family]]
</td><td>
<b>Next Topic:</b> [[4.4. Implement Backstab Model Functionality|Standalone-Implement-Backstab-Model-Functionality]]
</td></tr></table>
