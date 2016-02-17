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

<table><tr><td>
<b>Previous Topic:</b> [[4.2. Set Up Backstab Family|Standalone-Set-Up-Backstab-Family]]
</td><td>
<b>Next Topic:</b> [[4.4. Implement Backstab Model Functionality|Standalone-Implement-Backstab-Model-Functionality]]
</td></tr></table>
