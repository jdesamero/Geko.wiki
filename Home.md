Welcome to the Geko wiki!

```php
<?php

//
class Gloc_Layout_Template extends Gloc_Layout
{
	private $oPost;
		
	//
	public function init( $bUnshift = FALSE ) {
		
		parent::init( $bUnshift );
		
		$this->oPost = $this->newPost();
		...
		
		return $this;
	}
	
	//
	public function echoEnqueue() {
		wp_enqueue_script( ... );
		wp_enqueue_style( ... );
	}
	
	//
	public function echoHeadLate() {
		
		$aJsonParams = array( ... );
		
		?>
		<script type="text/javascript">
				
			jQuery( document ).ready( function( $ ) {

				var oParams = <?php echo Zend_Json::encode( $aJsonParams ); ?>;
				
			} );
			
		</script>
    		<?php	
	}
	
	//
	public function echoContent() {
		
		?>
		...
		<body class="<?php echo $this->applyBodyClass( implode( ' ', Geko_Browser::detect() ) ); ?>">
		...
		<?php
	}

}

```