TO DO:

Add screenshots of Wordpress back-end interface.

`includes\functions.inc.php`

```php
<?php

...

$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	...
	'navmng.lang' => TRUE
	...
) )->init()->run();

```

## Using `e_*()` and `l_*()` Methods

In a Geko layout class definition, you can define an `$_aLabels` property. You then define numerically indexed items (usually starting at 101) that correspond to strings that are translatable. In the Wordpress backend, you can then define the translations for the strings in other languages.

The `e_*()` method echos the string directly, and the `l_*()` returns a string value that can then be further manipulated or used in function arguments.

```php
<?php

// in "layout_main.php"
class Gloc_Layout_Main extends Gloc_Layout
{
	
	protected $_aLabels = array(
		101 => 'Copyright %s',
		...
		104 => 'Search'
	);

	//
	public function echoBodyHeader() {
		?>
		<!-- Search Form -->
		<form>
			...
			<!-- below, the string is echoed directly -->
			<input type="submit" value="<?php $this->e_104(); ?>" />
		</form>
		<?php
	}
	
	//
	public function echoBodyFooter() {
		
		// below, the string is returned as a value, which is then used as a function argument
		
		?>
		<div class="copyright"><?php printf( $this->l_101(), date( 'Y' ) ); ?></div>
		<?php
	}

}

```