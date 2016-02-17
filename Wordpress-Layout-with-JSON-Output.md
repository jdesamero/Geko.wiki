[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

A layout class responsible for rendering a particular page template (eg: `homepage.php`) can be used to output JSON formatted data for use in AJAX calls.

This allows related code to be placed in the same template class. Say the main content is in the url 
`http://some.domain.com/foo/`. The ajax content can be accessed at 
`http://some.domain.com/foo/?ajax_content=1&section=[some_section]`.

Ajax content methods follow the format `get[SomeSection]Ajax()`, where the method name is camelized. 
So for instance, the method `getThingDetailsAjax()` will correspond to 
`.../?ajax_content=1&section=thing_details`.

```php
<?php

//
class Gloc_Layout_Template extends Gloc_Layout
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