[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Set Up `Backstab` Family

We need to set up our Backstab family attributes, so that when the form is submitted, it will send the request to the appropriate URL, which in turn resolves to the Service class we set up in the [previous page](Standalone-Define-a-Service-Class). We can then also set up the `success` handler for the Ajax request.

### Backstab Family Attributes

Below is a summary of the attributes that we need to set up so that the Ajax request URL of the submitted form is `http://somedomain.com/somedir/srv/thing/?_action=update`.

| Attribute | Description | Example Value |
| --- | --- | --- |
| `script` | [Key-value pairs](Class-Reference-Layout#standalone-deployment) of useful URLs. The Backstab Framework uses `script.srv` to build the Ajax request URL. | [`Geko.Params.script`](Geko-Client-side-Geko-Params-Global) |
| `name` |  | `thing` |
| `model.params.autoUrl` |  | `srv` |
| `model.params.params` |  | `_action=update` |

Here's the actual Javascript implementation:

```javascript
...

var scripts = Geko.Params.script;

Tmpl.setNamespace( 'Thing.Details', Backstab.family( {
	
	script: scripts,
	name: 'thing',
	
	model: {
		
		params: {
			autoUrl: 'srv',
			params: '_action=update'
		},
		
		extend: {
			...


```

> **Tip:** [`Geko.Params`](Geko-Client-side-Geko-Params-Global) is set up in the `Tmpl_Aux_Main` Layout class.

### Call `save()` on Backstab Model

Calling `save()` on the model triggers an ajax request to the URL above.

Next, in `itemView.extend.submit`, we implement a `success` callback function to `this.model.save()`, which has two arguments: `oModel` and `oRes`.

Make note of `oRes`, which is the JSON response returned by the Service class (`Srv_Thing`). We would then use the values in `oRes` to set the states of various elements in our form, or display success/error notification messages. For the time being, we'll simply `console.log()` `oRes` and confirm that we are getting the expected values from the Service class.

```javascript
...

itemView: {
	
	...
	
	extend: {
		
		...
		
		submit: function( e ) {
			
			var _this = this;
			
			this.status.reset().loading( true );
			
			this.model.save( this.getModelDataFromElem(), {
				success: function( oModel, oRes ) {
					
					console.log( oRes );
					
					_this.status.loading( false );
				}
			} );
			
			return false;
		},
		
		...

```

## Test the Ajax Request

To test all of our hard work above, we submit the form and check the Javascript console.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_test_service_class.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/flexadmin_form_test_service_class.png" width="277" /></a> |
| :---: |
| __Submitted Form Data to Test Service Class Response__ |

We should get the result below:

```
In Javascript Console:

>  Object {
>	context="service",
>	request= Object {
>		_action="update",
>		description="I am a meat snack. I am yummy!",
> 		name="beef_jerk",
> 		label="Beef Jerky",
>		thing_type="meat"
>	},
>	status=999,
>	testing="abc 123"
> }
```

<table><tr><td>
<b>Previous Topic:</b> [[5.1. Define a Service Class|Standalone-Define-a-Service-Class]]
</td><td>
<b>Next Topic:</b> [[5.3. Define an Entity Record Class|Standalone-Define-an-Entity-Record-Class]]
</td></tr></table>