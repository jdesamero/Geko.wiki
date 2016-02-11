[Main](/jdesamero/Geko/wiki) → [[Standalone Development]]

```javascript

Tmpl.setNameSpace( 'SignUp.Details', Backstab.family( {
	
	script: scripts,
	name: 'profile',
	
	model: {
		params: {
			autoUrl: 'srv',
			params: '_action=sign_up'
		},
		extend: {
			// define model attributes
		}
	}
	
} );

```