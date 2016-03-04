We learned in previous tutorials how the Geko Framework [inflects](Geko-Framework-Features#inflection) a given URL and checks to for a matching [Layout](Standalone-Create-a-Page#inflection) or [Service](Standalone-Define-a-Service-Class#inflection) class.

## Layout Class

* `http://somedomain.com/somedir/thing/foo/bar/baz/`

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	...
	
	public function echoContent() {
		
		print_r( $this->getLeftovers() );
		
		$oRouter = $this->regGet( 'router' );
		print_r( $oRouter->getPathItems() );

	}
	
}
```

**Result:**

```
Array
(
    [0] => foo
    [1] => bar
    [2] => baz
)

Array (
    [0] => thing
    [1] => foo
    [2] => bar
    [3] => baz
)

```

## Service Class

* `http://somedomain.com/somedir/srv/thing/some_stuff/foo/bar/baz/`
* `http://somedomain.com/somedir/srv/thing/foo/bar/baz/?_action=some_stuff`

```php
<?php

//
class Srv_Thing extends Gloc_Service
{
	...
	
	public function processSomeStuff() {
		
		$oRouter = Geko_App::get( 'router' );
		
		$this
			->setResponseValue( 'leftovers', $this->getLeftovers() )
			->setResponseValue( 'path_items', $oRouter->getPathItems() )
		;
		
	}
	
}
```

**Result:**

```
{
	"context": "service",
	"leftovers": [ "foo", "bar", "baz" ],
	"path_items": [ "srv", "thing", "foo", "bar", "baz" ],
	"status": 999
}
```