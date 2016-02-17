[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Implement Client-side Functionality](Standalone-Implement-Client-side-Functionality)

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

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_input_validation_error_display.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_input_validation_error_display.png" width="277" /></a> |
| :---: |
| __Form Displaying Input Validation Error Messages__ |

<table><tr><td>
<b>Previous Topic:</b> [[5.5. Implement Input Validation|Standalone-Implement-Input-Validation]]
</td><td>
<b>Next Topic:</b> [[6. Save Submitted Form Data|Standalone-Save-Submitted-Form-Data]]
</td></tr></table>
