Geek Oracle enhances Wordpress theme development by implementing a class-based layout rendering strategy that allows complex code to be structured in a more easy to maintain manner.

## Index

* [[Directory Structure|Theme Development#directory-structure]]
* [[Initialization|Theme Development#initialization]]
* [[Rendering|Theme Development#rendering]]
* [[Main Layout|Theme Development#main-layout]]
	* [[layout_main.php]]
* [[Widgets|Theme Development#widgets]]
* [[Page Templates|Theme Development#page-templates]]

## Directory Structure

Theme directory structure

	wp-content/
		themes/
			[theme name]/
				...
				homepage.php
				images/
				includes/
					...
					functions.inc.php
					library/
						Gloc/
							...
							Layout/
								Render.php
							Layout.php
							...
				layout_main.php
				layout_widgets.php
				page.php
				single.php
				styles/
					...
				style.css
				...


## Initialization

Initialization `includes/functions.inc.php`

```php
<?php

...

function geko_render_template() {
	include( TEMPLATEPATH . '/render.php' );
}

...

```

## Rendering

The `render.php` file includes the classes from `layout_main.php`, `layout_widgets.php`, and the current 
page template.

The `init()` method is called on each layout class, which in turn registers it to another class (an 
instance of `Geko_Layout_Renderer`), which basically outputs a page by calling its `render()` method.

```php
<?php

require_once( TEMPLATEPATH . '/layout_main.php' );
require_once( TEMPLATEPATH . '/layout_widgets.php' );

// initialize the various layout classes
// layout classes are an instance of Geko_Layout
Gloc_Layout_Main::getInstance()->init();
Gloc_Layout_Widgets::getInstance()->init();

// loads the current Wordpress page template
Gloc_Layout_Template::getInstance()->init();

// render the final layout
// the layout renderer class is an instance of Geko_Layout_Renderer
Gloc_Layout_Renderer::getInstance()->render();

```

In the above example, there is essentially a "stack" of three layout classes (`Gloc_Layout_Main`, 
`Gloc_Layout_Widgets`, and `Gloc_Layout_Template`). It's possible to add more, if need be.

```php
<?php
...
Gloc_Layout_Template::getInstance()->init();

// additional layouts
Gloc_Layout_Foo::getInstance()->init();
Gloc_Layout_Bar::getInstance()->init();
Gloc_Layout_Baz::getInstance()->init();
...

```

## Main Layout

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
		</head>
		
		<body class="<?php echo $this->applyBodyClass( $sBodyClass ); ?>">
			...
		</body>
		
		</html>
		<?php
	}

}
```

More details [here](layout_main.php).

## Widgets

The widgets class `layout_widgets.php`.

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

## Page Templates

A template class. Can be `homepage.php`, `page.php`, `single.php`, etc.

At the end of the class declaration, `geko_render_template()` is called which renders the final page output.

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

geko_render_template();

```
