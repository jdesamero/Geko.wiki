[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Theme Development](Wordpress-Theme-Development)

The `layout_widgets.php` file has the code for the `Gloc_Layout_Widgets` class. As the name suggests, 
it's a class where you can place code for re-useable widgets such as navigation menus, pagination links, 
breadcrumb trails, etc.

```php
<?php

//
class Gloc_Layout_Widgets extends Gloc_Layout
{

	//
	public function echoPagination() {
		?><div class="navigation"><?php
			...
		?></div><?php
	}
	
	//
	public function echoNavMenu() {
		...
	}
	
	//
	public function echoNavBreadcrumb() {
		...
	}

}

```
