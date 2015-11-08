Geek Oracle enhances Wordpress theme development by implementing a class-based layout rendering strategy that allows complex code to be structured in a more easy to maintain manner.

## Index

* [[The Problem with Wordpress Template Files|Theme Development#the-problem-with-wordpress-template-files]]
* [[Layout Classes Explained|Theme Development#layout-classes-explained]]
* [[Directory Structure|Theme Development#directory-structure]]
* [[Initialization|Theme Development#initialization]]
* [[Rendering|Theme Development#rendering]]
* [[Main Layout|Theme Development#main-layout]]
	* [[layout_main.php]]
* [[Widgets|Theme Development#widgets]]
	* [[layout_widgets.php]]
* [[Page Templates|Theme Development#page-templates]]

Back to [Home](/jdesamero/Geko/wiki)

## The Problem with Wordpress Template Files

_For background, see [Wordpress: Stepping Into Templates](http://codex.wordpress.org/Stepping_Into_Templates)._

A basic Wordpress page template usually has the following structure:

```php
<?php get_header(); ?>

<!-- template code goes here -->

<?php get_sidebar(); ?>
<?php get_footer(); ?>
```

This type of structure is usually sufficient for simple layouts. But it makes it pretty cumbersome in 
implementing layout variations (eg: wide, 2 column, 3 column, etc...). 

For instance, the code for the header and footer are located in different files, `header.php` and `footer.php` 
respectively, making it hard to see the full layout structure in one go. _(Other issues, structural variations, 
custom Javascript code for each page, optional information, sections...)_

We attempt solve this problem through the use of layout classes. This basically allows you to define 
the general layout structure in one class, and then define "hooks" where specific content should be 
rendered. Other layout classes can then implement these hooks as needed, depending on what content and 
functionality should be shown.

## Layout Classes Explained

A layout class is a singleton class, which is an instance of `Geko_Layout`. Layout classes work by 
implementing methods that begin with `echo`, like `echoOutputSomething`. Calling the corresponding 
`do` method (which would be `doOutputSomething`) invokes the corresponding `echo` methods in the 
stack of initialized/registered layout classes, if it exists.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	//
	public function echoMain() {
		?>
		<div class="container">
			<?php $this->doOutputSomething(); ?>
		</div>
		<?php
	}
}

//
class Gloc_Layout_Foo extends Gloc_Layout
{
	//
	public function echoOutputSomething() {
		?>
		<p>Foo</p>
		<?php
	}
}

//
class Gloc_Layout_Bar extends Gloc_Layout
{
	//
	public function echoOutputSomething() {
		?>
		<p>Bar</p>
		<?php
	}
}

//
class Gloc_Layout_Baz extends Gloc_Layout
{
	// has no echoOutputSomething(), so nothing happens here
}

// initialize
Gloc_Layout_Main::getInstance()->init();
Gloc_Layout_Foo::getInstance()->init();
Gloc_Layout_Bar::getInstance()->init();
Gloc_Layout_Baz::getInstance()->init();

// render
Gloc_Layout_Renderer::getInstance()->render();

```

The output in the above example would be:

```html
<div class="container">
	<p>Foo</p>
	<p>Bar</p>
</div>
```

Note that the layouts are rendered in the order in which they are loaded. Also, 
`Gloc_Layout_Renderer::getInstance()->render()` will attempt to call `doMain()` on the "stacked" 
layouts, therefor, `echoMain()` should be called in at least one of the layout classes.

Be careful to not call a `do` method within its corresponding `echo` method as this will cause an 
infinite loop.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	//
	public function echoMain() {
		// Will cause an infinite loop!!!
		$this->doMain();
	}
}

```

## Directory Structure

Theme directory structure

	wp-content/
		themes/
			[theme name]/
				...
				etc/
					register.xml
				functions.php
				homepage.php
				images/
				includes/
					...
					functions.inc.php
					library/
						Gloc/
							...
							Layout/
								Renderer.php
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

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	...
}


$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	...	
) )->init()->run();

```

## Rendering

The `Renderer.php` file includes the classes from `layout_main.php`, `layout_widgets.php`, and the current 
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

The `layout_main.php` file has the code for the `Gloc_Layout_Main` class, which is the first layout class 
that gets loaded. It should define an `echoMain()` method which is called by `Gloc_Layout_Renderer::getInstance()->render()`.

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
		
        $this->doEnqueue();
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

The `layout_widgets.php` file has the code for the `Gloc_Layout_Widgets` class. As the name suggests, 
it's a class where you can place code for re-useable widgets such as navigation menus, pagination links, 
breadcrumb trails, etc.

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

More details [here](layout_widgets.php).

## Page Templates

_For background, see [Wordpress: Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy)._

Instead of implementing calls to `get_header()`, `get_footer()`, etc., a page template, such as 
`homepage.php`, `page.php`, `single.php`, etc. now has a class definition for `Gloc_Layout_Template`. 
This class now implements the "hooks" which get called in `Gloc_Layout_Main`.

At the end of the class declaration, `geko_render_template()` is called which renders the final page output.

Below is a rough class definition for `page.php`, which displays the content of a Wordpress page.

```php
<?php

//
class Gloc_Layout_Template extends Gloc_Layout
{	
	
	//
	public function echoEnqueue() {
		$this
            ->enqueueScript( ... );
		    ->enqueueStyle( ... );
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
		
        $this->doEnqueue();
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

Below is a rough class definition for `index.php`, which displays a list of the most recent Wordpress 
posts.

```php
<?php

//
class Gloc_Layout_Template extends Gloc_Layout
{	
	//
	public function echoContent() {
		
		$aPosts = $this->newPost_Query();
				
		?>
		<h1><a href="<?php bloginfo( 'url' ); ?>" title="<?php bloginfo( 'name' ); ?>" rel="home"><?php bloginfo( 'name' ); ?></a></h1>
		<h2>Total Posts: <?php echo $aPosts->getTotalRows(); ?></h2>
		
		<?php $this->doPagination(); ?>
		
		<?php foreach ( $aPosts as $oPost ): ?>
			<div id="post-<?php $oPost->echoId(); ?>" class="<?php echo $this->applyPostClass( '' ); ?>">
				<div class="entry-content">
					<h2><a href="<?php $oPost->echoUrl(); ?>" title="<?php $this->pw( $this->l_103(), $oPost->escgetTitle() ); ?>" rel="bookmark"><?php $oPost->echoTitle(); ?></a></h2>
					<p><?php $oPost->echoDateCreated(); ?> - <?php $oPost->echoTimeCreated(); ?></p>
					<p><?php $oPost->echoTheExcerpt( 300 ); ?></p>
					...
				</div>
			</div>
		<?php endforeach; ?>
		
		<?php $this->doPagination(); ?>
		
		<?php
	}
	
}

geko_render_template();

```
