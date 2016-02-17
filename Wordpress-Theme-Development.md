[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

Geek Oracle enhances Wordpress theme development by implementing a class-based layout rendering strategy that allows complex code to be structured in a more easy to maintain manner.

## Index

* [The Problem with Wordpress Template Files](Wordpress-Theme-Development#the-problem-with-wordpress-template-files)
* [Layout Classes Explained](Wordpress-Theme-Development#layout-classes-explained)
* [Directory Structure](Wordpress-Theme-Development#directory-structure)
* [Bootstrap](Wordpress-Theme-Development#bootstrap)
* [Main Layout](Wordpress-Theme-Development#main-layout)
	* [layout_main.php](Wordpress-layout_main.php)
* [Widgets](Wordpress-Theme-Development#widgets)
	* [layout_widgets.php](Wordpress-layout_widgets.php)
* [Page Templates](Wordpress-Theme-Development#page-templates)

Back to [Home](/jdesamero/Geko/wiki)

## The Problem with Wordpress Template Files

> **Tip:** For background, see [Wordpress: Stepping Into Templates](http://codex.wordpress.org/Stepping_Into_Templates).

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
			[theme_folder]/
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

## Bootstrap

The `includes/functions.inc.php` should extend the `Geko_Wp_Bootstrap` class (which is a *Singleton*). This singleton is responsible for loading a number of optional components (via `config()` method) and rendering of the template (via `run()` method).

For more details see [includes/functions.inc.php](Wordpress-includes-functions.inc.php) and [Bootstrap Class](Class-Reference-Bootstrap#wordpress-deployment).

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	...
}


$oBoot = Gloc_Bootstrap::getInstance();

// "fluent" interface is employed, for convenience
$oBoot->config( array(
	...	
) )->init()->run();

```

### Configuration

Content to come...

### Rendering

Default rendering behavior is defined in the `templateInclude()` method of the `Geko_Wp_Bootstrap` class (`plugins/geko_core/library/Geko/Wp/Bootstrap.php`).

The default layout stack is:

| File | Class |
| --- | --- |
| `layout_main.php` | `Gloc_Layout_Main` |
| `layout_widgets.php` | `Gloc_Layout_Widgets` |
| `[active_template].php` | `Gloc_Layout_[ActiveTemplate]` |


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

More details [here](Wordpress-layout_main.php).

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

More details [here](Wordpress-layout_widgets.php).

## Page Templates

_For background, see [Wordpress: Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy)._

Instead of implementing calls to `get_header()`, `get_footer()`, etc., a page template, such as 
`homepage.php`, `page.php`, `single.php`, etc. now has a class definition that extends `Gloc_Layout`. This class now implements the "hooks" which get called in `Gloc_Layout_Main`.

### Naming

The naming of the class is directly related to the name of the Wordpress template file (very important in ensuring the class is loaded correctly). The class name should be prefixed with `Gloc_Layout_` followed by the camel-cased inflection of the file name, not including the `.php` extension. So, for example, the class name for file name `foo_bar_baz.php` will be `Gloc_Layout_FooBarBaz`. Dashes in the file name will be treated like an underscore, so for file name `one-two-three.php` the class name would be `Gloc_Layout_OneTwoThree`.

For more details see [Wordpress Layout Class Naming Conventions](Wordpress-Layout-Class-Naming-Conventions).

### Examples

Below is a rough class definition for `page.php`, which displays the content of a Wordpress page.

```php
<?php

//
class Gloc_Layout_Page extends Gloc_Layout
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

```

Below is a rough class definition for `index.php`, which displays a list of the most recent Wordpress 
posts.

```php
<?php

//
class Gloc_Layout_Index extends Gloc_Layout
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

```
