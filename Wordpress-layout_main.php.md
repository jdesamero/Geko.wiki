[Main](/jdesamero/Geko/wiki) → [[Wordpress-based Development]] → [Theme Development](Wordpress Theme Development)

Main layout class `layout_main.php`.

## Index

* [Method Naming Conventions](Wordpress layout_main.php#method-naming-conventions)
* [Layout Templates](Wordpress layout_main.php#layout-templates)

## Method Naming Conventions

You can pretty much define any arbitrary `echo` and corresponding `do` methods to suite your particular needs. 

There are, however, a number of Wordpress actions that are invoked when calling certain `do` methods:

```php
<?php

class Gloc_Layout_Main extends Gloc_Layout
{	

	//
	public function echoMain() {
		...
		$this->doWpHead();				// calls action 'wp_head'
		$this->doGetHeader();				// calls action 'get_header'
		$this->doWpFooter();				// calls action 'wp_footer'
		$this->doGetFooter();				// calls action 'get_footer'
		...
	}
	
	...
	
}

```

The file `layout_main.php` is usually the first in the stack of layout classes, and usually implements an 
`echoMain()` method, which typically contains the structure of the rendered pages.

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
			
			<?php $this->doBodyHeader(); ?>
							
			<?php if ( [current page template matches this] ): ?>
				
				<?php $this->doContent(); ?>
								
			<?php elseif ( [current page template matches this] ): ?>
				
				<div class="no_sidebar">
					<?php $this->doContent(); ?>				
				</div>
								
			<?php else ( [current page template matches this] ): ?>
				
				<div class="with_sidebar">
					<div class="left_column">
						<!-- do nav stuff here -->
					</div>
					<div class="main_column">
						<?php $this->doContent(); ?>				
					</div>
				</div>
				
			<?php endif; ?>
			
			<?php $this->doBodyFooter(); ?>
			
		</body>
		
		</html>
		<?php
		
		$this->doWpFooter();
	}
	
	//
	public function echoBodyHeader() {
		?>
		<div id="header">
			...
		</div>
		<?php
	}
	
	//
	public function echoBodyFooter() {
		?>
		<div id="footer">
			...
		</div>
		<?php
	}
	
}
```



