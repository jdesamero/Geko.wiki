The Geko Core Plugin contains shared libraries/code for other Geek Oracle themes and plugins. This is 
where PHP classes prefixed with `Geko*` can be found, as well as a number of correspoding jQuery plugins. 
It also includes a number of third-party libraries/code in which the Geko Core Plugin depends on. This 
includes: Zend Framework, phpQuery, some PEAR libraries, Javascript files (lots of jQuery plugins), and 
CSS files. This is new content.

[![Geko Core Plugin Activation](http://dev.geekoracle.com/wiki_images/Geko/geko_core_plugin.jpg)](http://dev.geekoracle.com/wiki_images/Geko/geko_core_plugin.jpg)

## Index

* [[Directory Structure|Geko Core Plugin#directory-structure]]
* [[index.php|Geko Core Plugin#loaderincphp]]
* [[conf/register.xml|Geko Core Plugin#confregisterxml]]

Back to [Home](/jdesamero/Geko/wiki)

## Directory Structure

A sample Wordpress deployment with Geek Oracle enhancements.

	.../wp-content/plugins/geko_core/
		conf/
			register.xml
		external/
			js/
			libs/
			styles/
			swf/
		index.php
		js/
		library/
			Geko/
			GekoTest/
			GekoX/
			Zend/
		srv/
			export.php
			pdf.php
			process.php
			thumb.php
			upload.php
		styles/
		testing/
	

## `index.php`

The `index.php` file is the main plugin file and essentially "bootstraps" the necessary libraries by 
setting the correct paths and URLs to the various script directories.

The loader does the following:

* Loads Zend framework, and auto-loader
* Loads the Geko classes
* Sets include paths to auto-load library directories
* Loads a bunch of other third-party libraries
* Reads data from `conf/register.xml` which is used in `wp_enqueue_script()` and `wp_enqueue_style()`
* Sets the path of service scripts via `Geko_Uri::setUrl( ... )`
* Creates an instance of `Zend_Log`, accessible via `Zend_Registry::get( 'logger' )`

## `conf/register.xml`

The `conf/register.xml` contains mappings to Javascript and CSS files, to be used with 
`wp_enqueue_script()` and `wp_enqueue_style()`.

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<data version-flags="jquery-ui" default-jquery-ui-version="1.9.2">
	
	<!-- JavaScript -->
	<scripts>
		...
		<file id="geko-jquery-anythingslider" src="##geko_core_uri##/external/js/jquery.anythingslider.js" dependencies="jquery geko-jquery-easing" />
		<file id="geko-jquery-bgiframe" src="##geko_core_uri##/external/js/jquery.bgiframe.js" dependencies="jquery" />
		<file id="geko-jquery-cookie" src="##geko_core_uri##/external/js/jquery.cookie.js" dependencies="jquery" />
		...
	</scripts>
	
	<!-- CSS -->
	<styles>
		...
		<file id="geko-jquery-jcarousel" src="##geko_core_uri##/external/styles/jquery.jcarousel.css" />
		<file id="geko-jquery-jscrollpane" src="##geko_core_uri##/external/styles/jquery.jscrollpane.css" />
		<file id="geko-jquery-mobilymap" src="##geko_core_uri##/external/styles/mobilymap/style.css" />
		...
	</styles>

</data>
```

When calling `wp_enqueue_script()` (or `wp_enqueue_style()`), the file will only be included once in 
and all dependencies will be loaded.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	//
	public function echoEnqueue() {
		wp_enqueue_script( 'geko-jquery-anythingslider' );
	}
	
	//
	public function echoMain() {
		
		?><!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
		<html xmlns="http://www.w3.org/1999/xhtml" <?php language_attributes() ?>>
		
		<head profile="http://gmpg.org/xfn/11">
			
			<!-- code below calls wp_head(), outputting enqueued scripts and styles -->
			<?php $this->doWpHead(); ?>
			...
			
		</head>	
		...
		<?php
	}
}
```

