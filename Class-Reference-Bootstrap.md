[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]]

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

The string `foo.mng` is broken up into 2 individual components, `foo` and `mng`.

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

Hard-coded Components

| Short | Description |
| --- | --- |
| `error` | Error |
| `debug` | Debug |
| `geo` | Geography |
| `currency` | Currency |
| `path` | Path |
| `load_ext` | Load Extensions |
| `db` | Database |
| `sess` | Session |
| `consts` | Constants |
| `setup` | Setup |
| `hooks` | Hooks |
| `gf` | Gravity Forms |

Abbreviation Map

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


