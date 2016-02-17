[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Geko Base Themes](Wordpress-Geko-Base-Themes)

Prerequisites: Wordpress deployment should already be set up.


**1. Create the Theme Folder and `style.css`**

In your FTP client, navigate to the `themes` folder. Create a new directory and give it the name of the theme you wish to create. For this example, we'll call it `scratch`.

Also in this folder, you will need to create a `style.css` file and add the following information (with your details, obviously!):

```css
/*
Theme Name: Scratch
Theme URI: http://geekoracle.com
Author: Stacey Masson
Author URI: http://stacey.geekoracle.com/
Description: Theme made from scratch.
Version: 0.1
*/
```

**2. Create `functions.php`**

Create a file called `functions.php` and add the following code:

```php
<?php

if ( class_exists( 'Geko_Loader' ) ) {
	
	Geko_Loader::addIncludePaths( sprintf( '%s/includes/library', TEMPLATEPATH ) );
	
	// rendering function
	function geko_render_template() {
		
		$sBootClass = Geko_Class::existsCoalesce( 'Gloc_Bootstrap', 'Geko_Wp_Bootstrap' );
		
		Geko_Singleton_Abstract::getInstance( $sBootClass )->renderTemplate();
	}
	
	// load theme specific customizations
	require_once( sprintf( '%s/includes/functions.inc.php', TEMPLATEPATH ) );
	
} else {
	
	add_action( 'template_redirect', create_function( '',
		'$a = get_theme_data( sprintf( "%s/style.css", TEMPLATEPATH ) );
		printf( "<p><strong>Error:</strong> The <strong>Geek Oracle Core</strong> plugin is not activated. Please set this up to enable this theme (%s).</p>", $a[ "Name" ] );
		die;'
	) );
	
	add_action( 'admin_notices', create_function( '',
		'$a = get_theme_data( sprintf( "%s/style.css", TEMPLATEPATH ) );
		printf( "<div class=\"error\"><p><strong>Error:</strong> The <strong>Geek Oracle Core</strong> plugin is not activated. Please set this up to enable this theme (%s).</p></div>", $a[ "Name" ] );'
	) );
	
}
```

**3. Create the `includes` folder and `functions.inc.php`**

Now you need to add some files and folders to your new theme directory. Create a folder called `includes`. In this folder, create a file called `functions.inc.php` and add the following code:

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	
}

$aDebug = FALSE;
// $aDebug = TRUE;

/* /
$aDebug = array(
	// 'enable' => '/::start/'
	// 'enable' => '/^Geko_Bootstrap::run/'
	// 'enable' => '/_Bootstrap/'
);
/* */

$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	
	// 'error' => FALSE,
	'debug' => $aDebug,
	
	// 'role.mng' => TRUE,
	
	// 'emsg.mng' => TRUE,
	
	// 'user.mng' => TRUE,
	// 'user.rewrite' => TRUE,
	// 'user.photo' => TRUE,
	// 'user.security' => TRUE,
	
	// 'cat.alias' => TRUE,
	// 'cat.tmpl' => TRUE,
	// 'cat.posttmpl' => TRUE,
	
	// 'post.meta' => TRUE,
	'page.meta' => TRUE
	
) )->init()->run();

```

**4. Create the `library` folder**

Within `includes` create a folder called `library`. In this folder, create another folder called `Gloc` (note casing). Inside `Gloc`, create a file called `Layout.php` (note casing) and add the following code:

```php
<?php

//
class Gloc_Layout extends Geko_Wp_Layout
{
     protected $_sRenderer = 'Gloc_Layout_Renderer';     
}
```

Now create a folder within `Gloc` called `Layout` (note casing). In this folder, create a file called `Renderer.php` (note casing) and add the following code:

```php
<?php

//
class Gloc_Layout_Renderer extends Geko_Wp_Layout_Renderer
{

}
```

Return to your theme directory (`scratch`). Here you should already have `index.php` and `style.css`. Now it's time to add another couple of files.


**5. Create Layout class files**

Next, create a file called `layout_main.php` and add the following code:

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	protected $_mStyles = 'geko-foundation';
	protected $_mScripts = 'geko-foundation';
	
	
	//
	public function echoMain() {
			
			$this->doEnqueue();
			?>
			
			<html>
			<head>
				<title><?php echo $this->applyTitle( '' ); ?></title>
				<?php $this->doWpHead(); ?>
			</head>
			<body>
				
				<?php $this->doContent(); ?>

			</body>
			</html>
			
			<?php
		
	}	
}

```
This file is the main layout for your theme. It comes pre-packaged with jQuery, Modernizr, and Foundation Framework.

In the same folder, create an `index.php` file and add the following code:

```php
<?php

//
class Gloc_Layout_Index extends Gloc_Layout
{
     
}

```
**6. Activate Theme**

Activate your theme in Dashboard by going to **Appearance** and clicking **Activate** beside your theme's name. If  you followed these steps, you should have everything you need to start building out your theme from scratch!