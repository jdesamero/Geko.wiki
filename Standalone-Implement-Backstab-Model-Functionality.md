[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)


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

```
In Javascript Console:

>  Object {
>	name="beef_jerky",
> 	label="Beef Jerky",
> 	thing_type="meat",
>	description="I am a meat snack."
> }
```

