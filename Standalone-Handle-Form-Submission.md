[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)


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

Click the `Save` button and you should see the result below in the Javascript console.

**Result:**

```
In Javascript Console:

> Form was submitted
```

