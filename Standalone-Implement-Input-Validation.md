[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

Client-side input validation is accomplished by implementing `model.extend.validate` as a [callback function](http://backbonejs.org/#Model-validate). The callback function takes an `oAttrs` argument that is used to check the values to be validated.

The return value of the callback should be `false` if there are no errors. If there are errors, an object should be returned. The properties of the object correspond to the model properties, and the values in turn are the validation error messages.

```javascript
...
model: {

	extend: {
		
		defaults: { ... },
		
		validate: function( oAttrs ) {
			
			var oErr = {};


			var sName = oAttrs.name;
			
			if ( !sName ) {
				oErr.name = 'Please enter a name!';
			} else {
				if ( !sName.match( /^[a-z0-9_-]+$/i ) ) {
					oErr.name = 'Invalid name format was provided!';
				}
			}
			
			if ( !$.trim( oAttrs.label ) ) {
				oErr.label = 'Please enter a label!';
			}
			
			if ( !$.trim( oAttrs.thing_type ) ) {
				oErr.thing_type = 'Please select a thing type!';
			}
			
			if ( !$.trim( oAttrs.description ) ) {
				oErr.description = 'Please enter a description!';
			}
			
			
			return ( $.isEmptyObject( oErr ) ) ? false : oErr ;
		}
		
	}
	
},
...
```

```javascript
...
itemView: {

	extend: {
		
		events: {
			'submit form': 'submit',
			'model:invalid this': 'error'
		},
		
		submit: function( e ) {
			
			this.model.save( this.getModelDataFromElem() );
			
			return false;
		},
		
		error: function( e, oModel, oError ) {
			
			console.log( oError );
		}
	}
	
},
...
```

```
In Javascript Console:

>  Object {
>	description="Please enter a description!",
> 	first_name="Please enter a name!",
> 	label="Please enter a label!",
>	thing_type="Please select a thing type!"
> }
```


<table><tr><td>
<b>Previous Topic:</b> [[4.4. Implement Backstab Model Functionality|Standalone-Implement-Backstab-Model-Functionality]]
</td><td>
<b>Next Topic:</b> [[4.6. Implement status Functionality|Standalone-Implement-status-Functionality]]
</td></tr></table>
