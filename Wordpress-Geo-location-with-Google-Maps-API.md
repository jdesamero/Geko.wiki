[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

# Back-end Setup

Prerequisites: Know about Entity and Query classes.

```
[theme_folder]/
	includes/
		library/
			Gloc/
				Page/
					Location/
						Manage.php
						Query.php
					Location.php
					Meta.php
					Query.php
				Page.php
```

Set up classes in ``includes\library\Gloc\Page\`:

* `Location.php`
* `Location/Query.php`
* `Location/Manage.php`


`includes/library/Gloc/Page/Location.php`

```php
<?php

// boilerplate
class Gloc_Page_Location extends Geko_Wp_Page_Location
{

}

```

`includes/library/Gloc/Page/Location/Query.php`

```php
<?php

// more boilerplate
class Gloc_Page_Location_Query extends Geko_Wp_Page_Location_Query
{

}

```


`includes/library/Gloc/Page/Location/Manage.php`

```php
<?php

//
class Gloc_Page_Location_Manage extends Geko_Wp_Page_Location_Manage
{
	protected $_aFields = array(
		'address_line_1',
		'city',
		'province_id',
		'postal_code',
		'latitude',
		'lat_offset',
		'longitude',
		'long_offset'
	);	
	
	//
	protected function __construct() {
		
		parent::__construct();
		
		$this->_aFieldLabels[ 'address_line_1' ] = 'Address';
	}
	
	//
	public function attachPage() {

		// use Geko_Wp_Page_Meta if Gloc_Page_Meta is not defined
		$oPage = Gloc_Page_Meta::getInstance()->getCurPage();
		
		// only activate for this category
		if ( $oPage && ( 'some_page_template.php' == $oPage->getPageTemplate() )  ) {
			parent::attachPage();
		}
		
	}
	
}

```

Bind the Location classes to the Entity and Query classes:

`includes/library/Gloc/Page.php`

```php
<?php

class Gloc_Page extends Geko_Wp_Page
{
	
	//
	public function init() {
		$this->addMetaHandler( 'Gloc_Post_Location' );		
		return parent::init();
	}
	
	...
}

```

`includes/library/Gloc/Page/Query.php`

```php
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

```php
<?php

// $oLoc is an instance of Gloc_Page or Geko_Wp_Page
foreach ( $aLocations as $oLoc ) {
	printf( '%s<br />', $oLoc->getAddress() );
	printf( '%s, %s<br />', $oLoc->getCity(), $oLoc->getProvinceAbbr() );
	printf( '%s<br />', $oLoc->getPostalCode() );
	printf( '( %s, %s )<br />', $oLoc->getLatitude(), $oLoc->getLongitude() );
}

```


# Front-end Setup

Listing

```php
<?php
...

// some_location_listing.php
class Gloc_Layout_SomeLocationListing extends Gloc_Layout
{
	//
	public function echoContent() {

		$aLocationFields = array( ... );

		$aLocations = $this->newPage_Query( array(
			'page_template' => 'some_page_template.php',
			'location_fields' => $aLocationFields
		), FALSE );
		
		...
	}

}

...
```

```php
<?php
...

$aLocationFields = array(
	'address_line_1' => array( 'as' => 'address' ),
	'city' => TRUE,
	'province_abbr' => TRUE,
	'postal_code' => TRUE,
	'latitude' => TRUE,
	'longitude' => TRUE
);	

...
```


Details

```php
<?php
...

// some_page_template.php
class Gloc_Layout_SomePageTemplate extends Gloc_Layout
{

}

...
