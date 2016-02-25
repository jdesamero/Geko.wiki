[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

So, remember `tmpl-status` mentioned in the [Set Up Javascript File... Section](Standalone-Set-Up-Javascript-File-and-Add-to-register.xml#add-the-javascript-file-to-registerxml)? This comes into play now.

`Tmpl.Status` is a constructor for an object that encapsulates the changes in status of a view. Usually involves the showing/hiding of:

* Notification messages (success, failure, etc.)
* Loading indicator (during AJAX request)
* Field specific error messages (in forms)
* Etc.

Instead of manipulating elements in the view directly, we simply call the appropriate methods on the status object, which gives us consistent status handling on all views.

* itemView.params.status → Tmpl.Status
* itemView.params.postInit → Tmpl.Status
* itemView.extend.submit →
* itemView.extend.error →


```javascript
...
itemView: {
	
	params: {
		
		status: Tmpl.Status,
		
		postInit: function() {
			this.status.setTopAnchor( 'top' ).setLoadElemSel( 'button[type="submit"] span' );
		}
		
	},

	extend: {
		
		events: { ... },
		
		submit: function( e ) {
			
			this.status.reset().loading( true );
			
			this.model.save( this.getModelDataFromElem() );
			
			return false;
		},
		
		error: function( e, oModel, oError ) {
			
			this.status.errors( oError, 'Some of the information you provided is invalid!' ).loading( false );
		}
	}
	
},
...

```

To test, go to the form (in `http://somedomain.com/thing/`) and ensure all the fields are blank. Click the `Save` button and various error notification messages should now be displayed in the form.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_input_validation_error_display.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_input_validation_error_display.png" width="277" /></a> |
| :---: |
| __Form Displaying Input Validation Error Messages__ |

<table><tr><td>
<b>Previous Topic:</b> [[4.5. Implement Input Validation|Standalone-Implement-Input-Validation]]
</td><td>
<b>Next Topic:</b> [[5. Save Submitted Form Data|Standalone-Save-Submitted-Form-Data]]
</td></tr></table>
