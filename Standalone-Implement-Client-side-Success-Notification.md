[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Implement Backstab Success Handler

Again, we go to `itemView.extend.submit` and modify the `success` handler of the Ajax request. Let's now consider the `oRes` parameter. In the previous section, we used the `setResponseValue()` method in the Service class to set `error` values if an exception is triggered. We can now test `oRes` if it has an `error` value, which would indicate an error state, otherwise, we would have a success state.

To implement the success notification, we simply call the `success()` method of the `status` object. It takes one string argument, which is the displayed success message.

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

To test, we simply submit our form.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_success_notification.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_success_notification.png" width="277" /></a> |
| :---: |
| __"Success" Notification__ |

<table><tr><td>
<b>Previous Topic:</b> [[5.3. Define an Entity Record Class|Standalone-Define-an-Entity-Record-Class]]
</td><td>
<b>Next Topic:</b> [[5.5. Implement Server-side Input Validation|Standalone-Implement-Server-side-Input-Validation]]
</td></tr></table>