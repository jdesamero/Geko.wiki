# Back-end Setup

```
[theme_folder]\
	includes\
		library\
			Gloc\
				Page\
					Location\
						Manage.php
						Query.php
					Location.php
					Meta.php
					Query.php
				Page.php
```

`includes\library\Gloc\Page.php`

```php
<?php

class Gloc_Page extends Geko_Wp_Page
{
	
	//
	public function init() {
		$this->addMetaHandler( 'Geko_Wp_Post_Location' );		
		return parent::init();
	}
	
	...
}

```

`includes\library\Gloc\Page\Query.php`

```php
<?php

<?php

class Gloc_Page_Query extends Geko_Wp_Page_Query
{

	//
	public function initHooks() {
		
		parent::initHooks();		
		$this->addPlugin( 'Geko_Wp_Post_Location_QueryPlugin' );
		
		return $this;
	}
	
	...
}

```


# Front-end Setup

Content to come...
