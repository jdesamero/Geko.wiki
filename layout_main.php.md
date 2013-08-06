Main layout class `layout_main.php`.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{

	//
	public function init( $bUnshift = FALSE ) {
		...
	}
	
	//
	public function echoEnqueue() {
		...
	}

	//
	public function echoMain() {
		
		$sBodyClass .= ... ;
		
		?><!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
		<html xmlns="http://www.w3.org/1999/xhtml" <?php language_attributes(); ?>>
		
		<head profile="http://gmpg.org/xfn/11">
			...
			<?php $this->doMeta(); ?>
			...
			<?php $this->doHeadEarly(); ?>
			...
			<?php $this->doWpHead(); ?>
			...
			<?php $this->doHeadLate(); ?>
			...
		</head>
		
		<body class="<?php echo $this->applyBodyClass( $sBodyClass ); ?>">
			...
		</body>
		
		</html>
		<?php
	}

}
```

## With Ajax Output

The main layout class can be configured to generate Ajax output.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{

	//
	public function echoMain() {

		if ( $_GET[ 'ajax_content' ] || $this->is( 'page_template:page_ajax.php' ) ) {
			
			$this->doAjaxContent();
			
		} else {

			?><!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
			<html xmlns="http://www.w3.org/1999/xhtml" <?php language_attributes() ?>>
			
			<head profile="http://gmpg.org/xfn/11">
				...

			</head>
			
			<body class="<?php echo $this->applyBodyClass( '' ); ?>">
				...
				<?php $this->doBodyHeader(); ?>
				...
				<?php $this->doContent(); ?>
				...
				<?php $this->doFooterHeader(); ?>
				...
			</body>
			
			</html>
			<?php
		}
	}
	
	//
	public function echoBodyHeader() {
		...
	}
	
	//
	public function echoBodyFooter() {
		...
	}
	
}
```

This allows related code to be placed in the same template class. Say the main content is in the url 
`http://some.domain.com/foo/`. The ajax content can be accessed at 
`http://some.domain.com/foo/?ajax_content=1&section=[some section]`.

Ajax content methods follow the format `get[SomeSection]Ajax()`, where the method name is camelized. 
So for instance, the method `getThingDetailsAjax()` will correspond to 
`.../?ajax_content=1&section=[some section]`.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{

	//
	public function echoHeadLate() {
		
		$oUrl = Geko_Uri::getGlobal();
		
		$aJsonParams = array(
			'script' => array(
				'url' => get_bloginfo( 'url' ),
				'curpage' => strval( $oUrl )
			)
		);
		
		?>		
		<script type="text/javascript">
					
			jQuery( document ).ready( function( $ ) {
				
				var oParams = <?php echo Zend_Json::encode( $aJsonParams ); ?>;
				
				$.get(
					oParams.script.curpage,
					{
						ajax_content: 1,
						section: 'thing_details',
						...
					},
					function ( data ) {
						...
					},
					'json'
				);
				
			} );
			
		</script>
		<?php
	}
	
	// main content
	public function echoContent() {		
		...
	}
	
	// ajax content
	
	// corresponds to "/url/?ajax_content=1&section=things"
	public function getThingsAjax() {		
		
		ob_start();
		
		// generate output
		...
		
		$sOut = ob_get_contents();
		ob_end_clean();
		
		return array(
			'content' => $sOut,
			'count' => $iCount
		);		
	}
	
	// corresponds to "/url/?ajax_content=1&section=thing_details"
	public function getThingDetailsAjax() {		
		...
	}
	
}
```

