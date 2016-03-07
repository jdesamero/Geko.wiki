[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

The Bootstrap class (`Geko_Bootstrap`), as the name suggests, is responsible for setting up the various components required to make the web site or application function. This applies to both Wordpress-based and standalone deployments.

### Inflection of Configuration Array Members

Take the following example:

```php
<?php

...

$oBoot->config( array(
	...	
	'foo.mng' => TRUE
	
) )->init()->run();

```

[Inflection](Geko-Framework-Features#inflection) takes place if a configuration array member has a boolean `TRUE` value.

In the example above, the key `foo.mng` is broken up into 2 individual components, `foo` and `mng`. The components are looked up in an [abbreviation map](Class-Reference-Bootstrap#abbreviation-maps) to see if it can be expanded. In the case of `mng` it is expanded to `Manage`, and `foo`, which doesn't have a match is capitalized to `Foo`.

The components are then brought together, using an underscore (`_`), which results into `Foo_Manage`. [Dynamic class resolution](Geko-Framework-Features#dynamic-class-resolution) rules are applied to `Foo_Manage` manage until a matching class is found, and fails silently if not resolved.

So, to further clarify the example above, the existence of classes based on `foo.mng` is checked in the following order:

`Foo_Manage` → `Gloc_Foo_Manage` → `Geko_Wp_Foo_Manage` or `Geko_App_Foo_Manage` (depending on the deployment) → `Geko_Foo_Manage` → Finally, give up silently if no match is found

If a matching class is found and it is an instance of `Geko_Singleton_Abstract`, then it is initialized automatically by calling `init()` on it.

What if the class we want to initialize is something like `Gloc_FooBar_Manage`? The `FooBar` component should be lowercase/underscore inflected to `foo_bar`, so the key can be written as `foo_bar.mng`. The key for something like `Gloc_FooBa_BazQuux_Manage` would be written as `foo_bar.baz_quux.mng`.

### Abbreviation Maps

Abbreviation maps provide a way to shorten parameter names, which can aid in writing more concise code and possibly save a whole bunch of typing. Both Wordpress-based and standalone deployments will have it's own abbreviation map.

> **Tip:** The use of abbreviation maps is completely optional, so something like `foo.manage` will resolve accordingly to `Foo_Manage`, `Gloc_Foo_Manage`, etc.

The abbreviation map can be manipulated at run time by calling the boostrap instance constructor and calling the `mergeAbbrMap()`. Simply provide an associative array with custom values, and those will be merged with the default map. Existing values will be replaced, so make sure you know what you're doing.

```php
<?php

// also applies to Geko_Wp_Bootstrap
class Gloc_Bootstrap extends Geko_App_Bootstrap
{
	...
	
	protected function __construct() {
		
		parent::__construct();
		
		$this
			->mergeAbbrMap( array(
				'fyi' => 'ForYourInformation'
			) )
		;
	}

}

```

## Wordpress Deployment

**Class hierarchy:**

```
Geko_Bootstrap
	Geko_Wp_Bootstrap
		Gloc_Bootstrap
```

The Bootstrap class is used initializing/setting up of the theme. You can define values, invoke plugins, etc. The idea is that we can define components that can be used in the theme (Layout Classes, Service Classes, Custom Hooks, etc.). Can be simple as passing `TRUE`, or passing a bunch of parameters, or creating a component from scratch.

The bootstrap class file is defined in `.../<theme-folder>/includes/library/Gloc/Bootstrap.php`, which extends the `Geko_Wp_Bootstrap` base class. It is then invoked in the `.../<theme-folder>/includes/functions.inc.php` file.

**Class Definition:**

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	...
}

```

**Usage:**

```php
<?php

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

**Example:**

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	
}

$aDebug = FALSE;
// $aDebug = TRUE;

/* /
$aDebug = array(
	// 'enable' => '/::start/'
	// 'enable' => '/^Geko_Bootstrap::run/'
	// 'enable' => '/_Bootstrap/'
);
/* */

$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	
	// 'error' => FALSE,
	'debug' => $aDebug,
	
	// 'role.mng' => TRUE,
	
	// 'emsg.mng' => TRUE,
	
	// 'user.mng' => TRUE,
	// 'user.rewrite' => TRUE,
	// 'user.photo' => TRUE,
	// 'user.security' => TRUE,
	
	// 'cat.alias' => TRUE,
	// 'cat.tmpl' => TRUE,
	// 'cat.posttmpl' => TRUE,
	
	// 'post.meta' => TRUE,
	'page.meta' => TRUE
	
) )->init()->run();

```

**Hard-coded Components:**

| Short | Description |
| --- | --- |
| `error` | Error |
| `debug` | Debug |
| `geo` | Geography |
| `currency` | Currency |
| `path` | Path |
| `load_ext` | Load External Files |
| `db` | Database |
| `sess` | Session |
| `consts` | Constants |
| `setup` | Setup |
| `hooks` | Hooks |
| `gf` | Gravity Forms |

**Abbreviation Map:**

| Short | Full |
| --- | --- |
| `cat` | `Category` |
| `cont` | `Contact` |
| `custhks` | `CustomHooks` |
| `defcat` | `DefaultCategory` |
| `dlhis` | `DownloadHistory` |
| `expdate` | `ExpirationDate` |
| `emsg` | `EmailMessage` |
| `enum` | `Enumeration` |
| `lang` | `Language` |
| `loc` | `Location` |
| `mng` | `Manage` |
| `navmng` | `NavigationManagement` |
| `op` | `Operation` |
| `pnt` | `Point` |
| `posttmpl` | `PostTemplate` |
| `rslv` | `Resolver` |
| `tmpl` | `Template` |
| `wc` | `WooCommerce` |

## Standalone Deployment

**Class hierarchy:**

```
Geko_Bootstrap
	Geko_App_Bootstrap
		Gloc_Bootstrap
```

The bootstrap class file is defined in `.../<project-folder>/public/library/Gloc/Bootstrap.php`, which extends the `Geko_App_Bootstrap` base class. It is then invoked in the `.../<project-folder>/index.php` file.


**Hard-coded Components:**

| Short | Description |
| --- | --- |
| `error` | Error |
| `debug` | Debug |
| `geo` | Geography |
| `currency` | Currency |
| `logger` | Logger |
| `path` | Path |
| `load_ext` | Load External Files |
| `db` | `Geko_Db_*` |
| `sess` | `Geko_App_Session` |
| `match` | `*Match` |
| `router` | `*Router` |
| `router.path` | `Geko_Router_Path` |
| `router.file` | `*Router_Route_File` |
| `router.service` | `*Router_Route_Service` |
| `router.layout` | `*Router_Route_Layout` |
| `auth` | `Zend_Auth` |
| `rounter.auth` | `*Router_Route_Auth_Auth` |

**Abbreviation Map:**

| Short | Full |
| --- | --- |
| `addr` | `Address` |
| `cont` | `Contact` |
| `itm` | `Item` |
| `lang` | `Language` |
| `loc` | `Location` |
| `mng` | `Manage` |
| `prov` | `Province` |
| `tx` | `Taxonomy` |

