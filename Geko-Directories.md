Geek Oracle adds a number of other directories to an existing Wordpress deployment.

	[wordpress root]/
		...
		conf/
			register.xml
		js/
			...
		loader.inc.php
		srv/
			...
		styles/
			...
		swf/
			...
		libs/
			GeekOracleExtensions-TRUNK/
				library/
					Geko/
					...
			...
			mpdf/
			pearpkgs/
				...
				Spreadsheet_Excel_Writer-0.9.1/
				WideImage-11.02.19/
			phpQuery-0.9.5.386/
			...
			ZendFramework-1.10.6-geko/
				library/
					Zend/
		wp-config.php
		wp-content/
			...
		...
	
## `loader.inc.php`

The `loader.inc.php` file is called once, when a Geek Oracle theme or plug-in is loaded.

The loader does the following:

* Loads Zend framework, and auto-loader
* Loads the Geko classes
* Sets include paths to auto-load library directories
* Loads a bunch of other third-party libraries
* Reads data from `conf/register.xml` which is used in `wp_enqueue_script()` and `wp_enqueue_style()`
* Creates an instance of `Zend_Log`, accessible via `Zend_Registry::get( 'logger' )`

## `conf/register.xml`

Content to come...
