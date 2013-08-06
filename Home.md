Welcome to the Geko wiki!

Main layout class.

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
		</head>
		
		<body class="<?php echo $this->applyBodyClass( $sBodyClass ); ?>">
			...
		</body>
		
		</html>
		<?php
	}
		
```

The widgets class.

```php
<?php

//
class Gloc_Layout_Widgets extends Gloc_Layout
{

	//
	public function echoPagination() {
		?><div class="navigation"><?php
			...
		?></div><?php
	}
	
	//
	public function echoNavMenu() {
		...
	}
	
	//
	public function echoNavBreadcrumb() {
		...
	}

}
```

A template class.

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
		
		$oPage = $this->newPage();
		
		?>
		<div id="post-<?php $oPage->echoId(); ?>" class="<?php echo $this->applyPostClass(''); ?>">
			<h1><?php $oPage->echoTitle(); ?></h1>
			<div class="entry-content">
				<?php $oPage->echoTheContent(); ?>
				...
			</div>
		</div>
		<?php
		
		...
	}

}

```
