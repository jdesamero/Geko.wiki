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

<table><tr><td>
<b>Previous Topic:</b> [[5.5. Implement Input Validation|Standalone-Implement-Input-Validation]]
</td><td>
<b>Next Topic:</b> [[6. Define Service Class|Standalone-Define-Service-Class]]
</td></tr></table>
