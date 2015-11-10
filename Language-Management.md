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


`layout_main.php`

```php
<?php

//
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
			<input type="submit" value="<?php $this->e_104(); ?>" />
		</form>
		<?php
	}
	
	//
	public function echoBodyFooter() {
		?>
		<div class="copyright"><?php printf( $this->l_101(), date( 'Y' ) ); ?></div>
		<?php
	}

}

```