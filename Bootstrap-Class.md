The Bootstrap class is in functions.inc.php

```php

<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{

}

$aDb = array( 'Wp_Db_Adapter', array(
	'adapterNamespace' => 'Geko',
	'resolveNamedParams' => TRUE
) );

$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	...
	'db' => $aDb,
	...	
) )->init()->run();
```

Once set up, components can now be used...


```php
<?php

// get "db" component
$oDb = Geko_Wp::get( 'db' );
$oDb = Geko::get( 'db' );

// works on Geko_Wp_Layout class
$oDb = $this->regGet( 'db' );

...
```

**Using config()**

```php
<?php

$oBoot->config( array(
	
	'post.meta' => TRUE

) )->init()->run();

...
```

The above is equivalent to:

```php
<?php

Gloc_Post_Meta::getInstance()->init()		// -or-
Geko_Wp_Post_Meta::getInstance()->init()

// which ever class exists
...
```

**Passing Parameters**

```php
<?php

$oBoot->config( array(
	
	'login' => array(
		'emsg_password_reset_slug' => 'password-reset',
		'emsg_retrieve_password_slug' => array( 'bar', 'foo' ),		// "bar" is first arg, and "foo" is second
		'login_error_url' => NULL,
		'confirm_new_pass_url' => NULL,
		'new_password_url' => array(),			// No arguments
		'custom_pass_reset_url' => NULL			// NULL is first argument
	),

) )->init()->run();

...
```

The above is equivalent to:

```php
<?php

// Gloc_Login first, if it exists
// methods are called before "init()"
$oLogin = Geko_Wp_Login::getInstance();
$oLogin
	->setEmsgPasswordResetSlug( 'password-reset' )
	->setEmsgRetrievePasswordSlug( 'bar', 'foo' )
	->setLoginErrorUrl( NULL )
	->setConfirmNewPassUrl( NULL )
	->setNewPasswordUrl()
	->setCustomPassResetUrl( NULL )
	->init()
;

...
```

**Before and After Init**

```php
<?php

$oBoot->config( array(
	
	'loc.mng' => array(
		'ai:install' => array(),
		'ai:populate_continent_table' => array( array( 'NA' ) ),	// force array as first arg
		'ai:populate_country_table' => array( array( 'CA' ) ),
		'ai:populate_province_table' => array()		// no arguments
	)

) )->init()->run();

...
```

The above is equivalent to:

```php
<?php

$oLocMng = Geko_Wp_Location_Manage::getInstance();
		
$oLocMng->init()
	->install()
	->populateContinentTable( array( 'NA' ) )	
	->populateCountryTable( array( 'CA' ) )
	->populateProvinceTable()
;

...
```

Abbreviation Map

| Short | Full |
| ----- | ---- |
| cat | Category |
| cont | Contact |
| custhks | CustomHooks |
| defcat | DefaultCategory |
| dlhis | DownloadHistory |
| expdate | ExpirationDate |
| emsg | EmailMessage |
| enum | Enumeration |
| lang | Language |
| loc | Location |
| mng | Manage |
| navmng | NavigationManagement |
| op | Operation |
| pnt | Point |
| posttmpl | PostTemplate |
| rslv | Resolver |
| tmpl | Template |
| wc | WooCommerce |

