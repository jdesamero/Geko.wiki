Page navigation is achieved via the [[Geko Navigation Management Plugin|Navigation Management]].

TO DO:

* Need screenshots of Wordpress back-end showing navigation setup
* Show example front-end results

```php
<?php

class Gloc_Layout_Main extends Gloc_Layout
{
	//
	public function echoMain() {
		?>
		
		<!-- main -->
		<?php $this->doHeader(); ?>
		
		<!-- sidebar -->
		<?php $this->doSidebar(); ?>

		<?php
	}
	
	//
	public function echoHeader() {
		// show first level navigation
		?>
		<ul class="mainnav">
			<?php $this->doNavMenu( 'main', array( 'renderDepth' => 0 ); ?>
		</ul>
		<?php
	}
	
	//
	public function echoSidebar() {
		// show second level navigation
		?>
		<ul class="sidenav">
			<?php $this->doNavMenu( 'main', array( 'renderDepth' => 1 ); ?>
		</ul>
		<?php
	}

}
