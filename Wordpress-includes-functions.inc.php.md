[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Theme Development](Wordpress Theme Development)

For a comprehensive list of available options, see the [Bootstrap Class](Class-Reference-Bootstrap#wordpress-deployment).

The Bootstrap class is defined in `.../<theme-folder>/includes/library/Gloc/Bootstrap.php`.

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{

}

```

Being a singleton class, it is invoked in `.../<theme-folder>/includes/functions.inc.php`.

```php
<?php

// get singleton instance
$oBoot = Gloc_Bootstrap::getInstance();

// configure, initialize, and run
$oBoot->config( array(
	...
) )->init()->run();
```

**Using `config()`**

The `config()` method takes an associative array of parameters as an argument.

```php
<?php

...

$oBoot->config( array(
	
	'post.meta' => TRUE

) )->init()->run();

...
```

The above is equivalent to:

```php
<?php

...

Gloc_Post_Meta::getInstance()->init()		// -or-
Geko_Wp_Post_Meta::getInstance()->init()

// which ever class exists
...
```

**Passing Parameters**

```php
<?php

...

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

...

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

...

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

...

$oLocMng = Geko_Wp_Location_Manage::getInstance();
		
$oLocMng->init()
	->install()
	->populateContinentTable( array( 'NA' ) )	
	->populateCountryTable( array( 'CA' ) )
	->populateProvinceTable()
;

...
```

