[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Theme Development](Wordpress-Theme-Development)

Page navigation is achieved via the [Geko Navigation Management Plugin](Class-Reference-Wordpress-Navigation-Management).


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

        <!-- breadcrumbs -->
        <div class="breadcrumbs"><?php $this->doNavBreadcrumb( 'main' ); ?></div>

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
```

## Examples

### Setup in the Backend
![Backend Navigation Example](http://geekoracle.com/clientview/doc/nav3.jpg)
![Backend Navigation Example](http://geekoracle.com/clientview/doc/nav4.jpg)

### Rendered on the Frontend

**Basic One Level Nav**  
![Basic One Level Nav](http://geekoracle.com/clientview/doc/nav5.jpg)
  

***

**Basic One Level Side Nav**  
  
![Basic One Level Side Nav](http://geekoracle.com/clientview/doc/nav6.jpg)
  

***

**Drop Down Nav with One Level**  
   
![Drop Down Nav with One Level](http://geekoracle.com/clientview/doc/nav7.jpg)
  

***

**Side Nav with Two Levels**  
  
![Side Nav with Two Levels](http://geekoracle.com/clientview/doc/nav10.jpg)
![Side Nav with Two Levels](http://geekoracle.com/clientview/doc/nav8.jpg)


***
  
**Breadcrumbs**  
  
![Breadcrumbs](http://geekoracle.com/clientview/doc/nav11.jpg)  
  
![Breadcrumbs](http://geekoracle.com/clientview/doc/nav12.jpg)