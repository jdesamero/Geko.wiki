Main layout class `layout_main.php`.

## Index

* [[Method Naming Conventions|layout_main.php#method-naming-conventions]]
* [[Layout Templates|layout_main.php#layout-templates]]
* [[With Ajax Output|layout_main.php#with-ajax-output]]

Back to [Index](/jdesamero/Geko/wiki) > [[Theme Development]]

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

## Detecting the Current Page Template

_TO DO:_

* _Overview of Wordpress templates (file naming/routing/rewrites/etc...)_
* _Explain `is()` method_

## Layout Templates

The `addTemplate()` method can be used to group related page templates together. The needed layout 
variations can then be applied to each group by using the `isTemplateList()` method.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	
	//
	public function echoMain() {
		
		// register templates
		$this
			->addTemplate( 'page_template:homepage.php', 'custom', 'public' )
			->addTemplate( 'page_template:nosidebar.php', 'no_sidebar', 'public' )
			->addTemplate( 'page_template:page_login_update_profile.php', 'no_sidebar', 'protected' )
			->addTemplate( 'page_template:page_login.php', 'no_sidebar', 'unprotected' )
			->addTemplate( 'page_template:page_login_register.php', 'no_sidebar', 'unprotected' )
		;
				
		?><!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
		<html xmlns="http://www.w3.org/1999/xhtml" <?php language_attributes() ?>>
		
		<head profile="http://gmpg.org/xfn/11">
		
		</head>
		
		<body ... >
			
			...
			
			<?php if ( $this->isTemplateList( 'custom' ) ): ?>
				
				<!-- custom page layout -->
				<?php $this->_echoContent( 'custom' ); ?>
				
			<?php elseif ( $this->isTemplateList( 'no_sidebar' ) ): ?>
				
				<!-- no sidebar page layout -->
				<div id="container">
					<?php $this->_echoContent( 'no_sidebar' ); ?>
					<div class="clear"></div>
				</div>

			<?php else: ?>
				
				<!-- default page layout -->
				<div id="container">
					<div id="leftnavbox"><?php $this->doSidebar(); $this->doGetSidebar(); ?></div>
					<div id="content">
						
						<div class="breadcrumbs"><?php $this->doNavBreadcrumb( 'main' ); ?></div>
						
						<?php $this->_echoContent( 'default' ); ?>
						
						<div class="breadcrumbs"><?php $this->doNavBreadcrumb( 'main' ); ?></div>
					
					</div>
					<div class="clear"></div>
				</div>
				
			<?php endif; ?>
			
			...
			
		</body>
		
		</html>
		<?php
	}
	
	//
	public function _echoContent( $sPageLayout ) {
		// route content display
		if ( $this->isTemplateList( $sPageLayout, 'protected' ) ):
			if ( $this->isLoggedIn() ):
				// show protected page, since user is logged-in
				$this->doContent();
			else:
				// do not show protected page, user is NOT logged-in
				?>
				<div>
					<!-- show error message -->
				</div>
				<?php
			endif;
		elseif ( $this->isTemplateList( $sPageLayout, 'unprotected' ) ):
			if ( $this->isLoggedIn() ):
				// do not show unprotected page, user is ALREADY logged-in
				?>
				<div>
					<!-- show error message -->
				</div>
				<?php
			else:
				// show unprotected page, since user is NOT logged-in
				$this->doContent();
			endif;
		else:
			// page is public, so show
			$this->doContent();
		endif;
	}
	
}
```

## With Ajax Output

The main layout class can be configured to generate Ajax output.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{

	//
	public function echoMain() {

		if ( $_GET[ 'ajax_content' ] || $this->is( 'page_template:page_ajax.php' ) ) {
			
			$this->doAjaxContent();
			
		} else {

			?><!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
			<html xmlns="http://www.w3.org/1999/xhtml" <?php language_attributes() ?>>
			
			<head profile="http://gmpg.org/xfn/11">
				...

			</head>
			
			<body class="<?php echo $this->applyBodyClass( '' ); ?>">
				...
				<?php $this->doBodyHeader(); ?>
				...
				<?php $this->doContent(); ?>
				...
				<?php $this->doFooterHeader(); ?>
				...
			</body>
			
			</html>
			<?php
		}
	}
	
	//
	public function echoBodyHeader() {
		...
	}
	
	//
	public function echoBodyFooter() {
		...
	}
	
}
```

This allows related code to be placed in the same template class. Say the main content is in the url 
`http://some.domain.com/foo/`. The ajax content can be accessed at 
`http://some.domain.com/foo/?ajax_content=1&section=[some section]`.

Ajax content methods follow the format `get[SomeSection]Ajax()`, where the method name is camelized. 
So for instance, the method `getThingDetailsAjax()` will correspond to 
`.../?ajax_content=1&section=[some section]`.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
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

