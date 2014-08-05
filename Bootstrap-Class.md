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

Using config

```php
<?php

$oBoot->config( array(
	
	'post.meta' => TRUE

) )->init()->run();

// The above calls
// Gloc_Post_Meta::getInstance()->init() -or-
// Geko_Wp_Post_Meta::getInstance()->init()
// which ever class exists

...
```

