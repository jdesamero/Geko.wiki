The Geko Service class allows you to save, update, and remove data from the database using AJAX, jQuery, and PHP.

The php file for your service class must be created in `includes/library/Gloc/Service` and it can be called whatever you like.

`includes/library/Gloc/Service/Example.php`

A bare-bones service file contains the following code, with your class name matching your filename for convention sake. Also note that the name of the public function (`processExample`) is up to you. Where it is defined will be handled shortly:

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
}
```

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
* `subaction` is what you wish to call your process function (mentioned above). 'process' is prepended to the beginning of the name you specify. So in this case, the function name will be `processExample`. Note that if you give this field a multi-word name (ex. `foo_bar`), the function name will be camelcased: `processFooBar`).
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
At this time the only method available for posts is the `updatePostMeta` method. There are, however, various methods available to handle user data which is the much more likely scenario in which you would use this class.
