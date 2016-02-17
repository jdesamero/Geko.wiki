[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Theme Development](Wordpress-Theme-Development)

Wordpress has a number of [conditional functions](https://codex.wordpress.org/Conditional_Tags) that let's you detect the type of content that is currently being displayed. These functions typically begin with `is_`. Commonly used ones are:

* `is_home()`
* `is_page()`
* `is_single()`

And there are [lots lots more](https://codex.wordpress.org/Conditional_Tags). Given a particular condition, you can then display a particular layout or structure.

```php
<?php is_home(): ?>
	<div class="wide-column"></div>
<?php is_single(): ?>
	<div class="left-column"></div>
	<div class="main-column"></div>
<?php else: ?>
	...
<?php endif; ?>
```

The `Geko_Wp_Layout` class implements an `is()` convenience method to simplify the definition of complex conditions.


```php
<?php
...

//
public function echoMain() {

	if ( $this->is( 'single|page' ) ) {
		// same as: if ( is_single() || is_page() )
		...
	} elseif ( $this->is( 'home' ) ) {
		// same as: if ( is_home() )
		...
	} else {
		...
	}

		
	// use colon (:) to pass parameters
	if ( $this->is( 'page:some-slug|single:other-slug' ) ) {
		// same as: if ( is_page( 'some-slug' ) || is_single( 'other-slug' ) )
		...
	} elseif ( $this->is( 'singular:some-post-type' ) ) {
		// same as: if ( is_singular( 'some-post-type' ) )			
		...
	}
	
	...
}
...
```

### Geko Specific Conditionals

The Geko Framework adds a number of additional conditionals rules.

| Rule | Description |
| --- | --- |
| `category_template` |  |
| `category_post_template` |  |
| `rewrite` |  |
| `body_class` |  |

## Layout Templates

During the course of a project, the layout display logic may change frequently as new templates are added. The `is()` method is a great way to write succinct rules, but can still get unwieldy.

```php
<?php
...
if ( $this->is( 'page_template:page_login.php,page_update_profile.php,page_register.php|singular:some-type' ) ) {
	// display particular layout, sidebars, styles, etc.
} elseif ( $this->is( 'page_template:page_foo.php,page_bar.php,page_baz.php|singular:other-type' ) ) {
	// display a layout/structure different from above
} else ...

```

### `$_aTemplates` Property

The Geko Framework provides a way to group related conditionals together. This is accomplished by defining an `$_aTemplates` property in the layout class. The property is an array, with each member being a string which has the following notation: `<conditional rule> <grouping 1> <grouping 2> ... <grouping N>`. The rule and groupings are delimited by a space (` `). A grouping is completely arbitrary, but for consistency should only contain lowercase characters (`a-z`), digits (`0-9`), underscores (`_`) and dashes (`-`).

```php
<?php
...
protected $_aTemplates = array(
	'page_template:page_foo.php layout1',
	'page_template:page_bar.php layout1',
	'page_template:page_baz.php layout2'
);

```

Alternatively, each member can be written as an array.

```php
<?php
...
protected $_aTemplates = array(
	array( 'page_template:page_foo.php', 'layout1' ),
	array( 'page_template:page_bar.php', 'layout1' ),
	array( 'page_template:page_baz.php', 'layout2' )
);

```

### `isTemplateList()` Method

The needed layout variations can then be applied to each group by using the `isTemplateList()` method. It takes a grouping as an argument.

```php
<?php
...
//
public function echoMain() {
	if ( $this->isTemplateList( 'layout1' ) ) {
		// this matches page_foo.php and page_bar.php
	} elseif ( $this->isTemplateList( 'layout2' ) ) {
		// this matches page_baz.php
	} else ...
}

```

More that one grouping can be specified, which allows for more complex logic. One grouping may relate to layout, and another may relate to access levels.

```php
<?php
...
protected $_aTemplates = array(
	'page_template:page_foo.php layout1 protected',
	'page_template:page_bar.php layout1 public',
	'page_template:page_baz.php layout2 public'
);

...
//
public function echoMain() {

	if ( $this->isTemplateList( 'protected' ) ) {
		if ( [do checks] ) {
			$this->echoPanel();
		} else {
			?><p>Access Denied!</p><?php
		}
	} else {
		// public, so no checks required here
		$this->echoPanel();
	}

}

public function echoPanel() {
	if ( $this->isTemplateList( 'layout1' ) ) {
		// this matches page_foo.php and page_bar.php
	} elseif ( $this->isTemplateList( 'layout2' ) ) {
		// this matches page_baz.php
	} else ...
}

```

### Full Example

The example below shows the entire class definition to provide some context.

```php
<?php

//
class Gloc_Layout_Main extends Gloc_Layout
{
	
	// register templates
	protected $_aTemplates = array(
		'page_template:homepage.php custom public',
		'page_template:nosidebar.php no_sidebar public',
		'page_template:page_login_update_profile.php no_sidebar protected',
		'page_template:page_login.php no_sidebar unprotected',
		'page_template:page_login_register.php no_sidebar unprotected'
	);
	
	//
	public function echoMain() {
			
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
