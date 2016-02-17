[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

There are scenarios where sometimes the deviation between the desktop and mobile version of a site is so great, that a responsive template cannot be implemented. Using the **Geko Framework**, it is possible to specify a custom template hierarchy that would only kick in if a site was being viewed through a mobile device.

Do this in `includes/functions.inc.php`

Type of device (mobile or desktop) is determined automatically by the `Geko_Wp_Resolver_Path_Mobile` instance.

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	
	//
	public function modifyResolverBeforeAddPath( $oResolve ) {
		
		// the "default" path is the fallback, in case a corresponding mobile template is not found/defined
		$oResolve->addPath( 'mobile', new Geko_Wp_Resolver_Path_Mobile(), array( 'default' ) );
		
		return $oResolve;
	}
	
}

```

Template files:

```
themes\
	[theme folder]\
		...
		index.php
		layout_main.php
		single.php
		style.css
		mobile\					// these would kick in if viewing site on mobile device
			index.php
			layout_main.php
			style.css
		...
```

The prefix for the mobile templates will be `Gloc_Layout_Mobile_`. In the case of `mobile/index.php`:

```php
<?php

// if only certain parts of the default (desktop) template needs to be modified, then the default template class can be extended
// if starting fresh, simply extend Gloc_Layout
class Gloc_Layout_Mobile_Index extends Gloc_Layout_Index
{
	
}

```

Same for `mobile/layout_main.php`

```php
<?php

// if starting fresh, simply extend Gloc_Layout instead of Gloc_Layout_Main
class Gloc_Layout_Mobile_Main extends Gloc_Layout_Main
{
	
}

```

Force toggling between mobile and desktop layout (via `toggle_device` URL query string)

*Note: This code may be eventually re-factored into Geko_Wp_Bootstrap for better re-usability.*

```php
<?php

//
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	
	//
	public function modifyResolverBeforeAddPath( $oResolve ) {
		
		// toggle the device view
		if ( isset( $_GET[ 'toggle_device' ] ) ) {
			
			$sDevice = $_GET[ 'toggle_device' ];
			
			if ( 'mobile' == $sDevice ) {
				$_SESSION[ 'current_device' ] = 'mobile';
			} elseif ( 'desktop' == $sDevice ) {
				$_SESSION[ 'current_device' ] = 'desktop';
			} else {
				unset( $_SESSION[ 'current_device' ] );
			}
			
		}
		
		$bUseMobileResolver = FALSE;
		
		if ( $sDevice = $_SESSION[ 'current_device' ] ) {
			
			// current device was set by the user
			if ( 'mobile' == $sDevice ) {
				$bUseMobileResolver = TRUE;
			}
			
		} else {
			$bUseMobileResolver = TRUE;
		}
		
		if ( $bUseMobileResolver ) {
			$oResolve->addPath( 'mobile', new Geko_Wp_Resolver_Path_Mobile(), array( 'default' ) );
		}
		
		return $oResolve;
	}
	
}

// get singleton instance
$oBoot = Gloc_Bootstrap::getInstance();

// configure, initialize, and run
$oBoot->config( array(
	...
	'sess' => TRUE			// initialize session handling
	...
) )->init()->run();

```
