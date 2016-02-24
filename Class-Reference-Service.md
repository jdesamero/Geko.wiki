[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

(Content to come...)

## Methods

(Content to come...)

### `process*()` Methods

This method is automatically executed based on a particular URL...

### `setResponseValue()` Method

(Content to come...)

## Wordpress Deployment

The Geko Service class allows you to save, update, and remove data from the database using AJAX, jQuery, and PHP.

The Service Class files are usually defined in `includes/library/Gloc/Service` and should be named according to the Geko Framework's [coding conventions](Coding-Conventions#classmethod-names). Below is a sample Service class:

`includes/library/Gloc/Service/Example.php`

```php
<?php
...
class Gloc_Service_Example extends Geko_Wp_Service
{
	const STAT_SUCCESS = 1;
	const STAT_ERROR = 999;
	
	protected $_sManageClassPrefix = 'Gloc_';
	
	public function processExample() {
		//service code
		$this->setStatus( self::STAT_SUCCESS );
	}
	
	public function processOtherAction() {
		...
	}
}
```

Within the Service Class, "process" methods are defined which correspond to actions sent via the AJAX request. These are prefixed with `process`, and the example above has two, `processExample()` and `processOtherAction()`. The method is executed when an incoming AJAX request with a particular parameter matches the method. The AJAX parameter itself is in lowercase and underscore format, which is then inflected to camel-case.

To use the service class via jQuery, make a call to `$.post` within an event, and pass it the following items:

```javascript
$.post(
	oParams.script.process,
	{
		_service: 'Gloc_Service_Example',
		_action: 'example',
		post_id: eElem.attr( 'data-id' ),
		extra_arg: 'extra_arg'	
	},
	function( res ) {
		//what to do with result
	},
	'json'
);
```

* `oParams.script.process` gives the `$.post` call access to our JSON parameters, particularly Geko's process script. The process script itself has the URL `http://[some.domain.com]/wp-content/plugins/geko_core/srv/process.php`.
* `action` corresponds to the class name of the service file you created. They much match exactly.
* `subaction` is what you wish to call your process function (mentioned above). 'process' is prepended to the beginning of the name you specify. So in this case, the function name will be `processExample()`. Note that if you give this field a multi-word name (ex. `other_action`), the function name will be camel-cased: `processOtherAction()`).
* `post_id` is an optional parameter. This will give the service class access to the post_id of the post you wish to alter.
* `extra_arg` is a hypothetical example to show that you can pass as many extra arguments as you wish (or none at all).
* `function( res )` handles anything you want to happen client-side with the result of your AJAX query (identical to what you would do with standard AJAX).

Back in your `Example.php` file, you can now use the data you passed through jQuery by using the key of the key/value pair you declared. This is done using the `$_REQUEST` array:

```php
<?php
...
$iPostId = intval( $_REQUEST[ 'post_id' ] );
```

Once you have access to your post's ID, you have access to all of its data and can get, change, or remove information from the post.

```php
<?php
...
$oPost = new Gloc_Post( $iPostId );
$sExampleText = $oPost->getMeta( 'example_text' ) );
// do something to $sExampleText
$this->updatePostMeta( $iPostId, array( 'example_text' => $sExampleText ) );

$this->setResponseValue( 'example_text', $sExampleText );
```

`setResponseValue` will provide you with a console log of the data passed.

Setting a response value for `debug` will provide you with the full details of your request in the console (all key/value pairs in your AJAX request, above and beyond those that have a reponse set).

```php
<?php
...
$this->setResponseValue( 'debug', $_REQUEST );
```

Other methods that are available to the service class can be found in `plugins/geko_core/library/Geko/Wp/Service.php`
At this time the only method available for posts is the `updatePostMeta()` method. There are, however, various methods available to handle user data which is the much more likely scenario in which you would use this class.

## Standalone Deployment

(Content to come...)

TO DO: Discuss URL/class resolution (e.g. `http://somedomain.com/somedir/srv/foo_bar/` resolves to class `Srv_FooBar`).