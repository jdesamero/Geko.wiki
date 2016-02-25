[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

Again, we go to `itemView.extend.submit` and modify the `success` handler of the Ajax request.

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

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_success_notification.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_success_notification.png" width="277" /></a> |
| :---: |
| __"Success" Notification__ |

<table><tr><td>
<b>Previous Topic:</b> [[5.3. Define an Entity Record Class|Standalone-Define-an-Entity-Record-Class]]
</td><td>
<b>Next Topic:</b> [[5.5. Implement Server-side Input Validation|Standalone-Implement-Server-side-Input-Validation]]
</td></tr></table>