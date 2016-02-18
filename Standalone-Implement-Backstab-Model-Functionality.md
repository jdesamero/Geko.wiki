[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

We now implement the `Model`. We define `model.extend.defaults` which defines the default property values of the model.

We also tweak the `submit()` method a little and do a `console.log` on `this.getModelDataFromElem()`. What does this do? The `getModelDataFromElem()` method of the `ItemView` gets the values from the `<form>` and populates the `Model` with it.

```javascript
...

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	...
	
	model: {

		extend: {
				
			defaults: {
				'name': '',
				'label': '',
				'thing_type': '',
				'description': ''
			}
				
		}
			
	},

	collection: false,

	itemView: {
	
		extend: {

			...
				
			submit: function( e ) {
				
				console.log( this.getModelDataFromElem() );
					
				return false;
			}
		}
		
	},
		
	listView: false

} ) );
...
```

> **Tip:** The keys above exactly match what's defined in the `<form>` (see the [Display a Form Section](https://github.com/jdesamero/Geko/wiki/Standalone-Display-and-Populate-a-Form)). 

Click the `Save` button on the form (in `http://somedomain.com/thing/`) and you should see the result below in the Javascript console.

**Result:**

```
In Javascript Console:

>  Object {
>	name="beef_jerky",
> 	label="Beef Jerky",
> 	thing_type="meat",
>	description="I am a meat snack."
> }
```

<table><tr><td>
<b>Previous Topic:</b> [[4.3. Handle Form Submission|Standalone-Handle-Form-Submission]]
</td><td>
<b>Next Topic:</b> [[4.5. Implement Input Validation|Standalone-Implement-Input-Validation]]
</td></tr></table>
