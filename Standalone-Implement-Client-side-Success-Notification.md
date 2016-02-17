[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)


```javascript
...

itemView: {
	
	...
	
	extend: {
		
		...
		
		submit: function( e ) {
			
			....
			
			this.model.save( this.getModelDataFromElem(), {
				success: function( oModel, oRes ) {
					
					if ( oRes.error ) {
						
						_this.status.errors( oRes.error_details, oRes.error_msg, oRes.error );							
					
					} else {
						
						_this.status.success( 'Thing was successfully modified!' );
					}
					
					_this.status.loading( false );
				}
			} );
			
			return false;
		},
		
		...
		
	}
	
},
...

```

<table><tr><td>
<b>Previous Topic:</b> [[6.2. Define an Entity Record Class|Standalone-Define-an-Entity-Record-Class]]
</td><td>
<b>Next Topic:</b> [[6.4. Implement Server-side Input Validation|Standalone-Implement-Server-side-Input-Validation]]
</td></tr></table>