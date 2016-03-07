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
		
		$oPath = $this->regGet( 'router.path' );
		// or: $oPath = Geko_App::get( 'router.path' );
		
		print_r( $oPath->getLeftovers() );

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

Array
(
    [0] => foo
    [1] => bar
    [2] => baz
)
```

What if our Layout class is something like `Tmpl_Foo_BarBaz_Quux`?

* `http://somedomain.com/somedir/foo/bar-baz/quux/one/two/three/`

The result from `getLeftovers()` will yield the "leftover" path fragments after the best matched Layout class is found.

```
Array
(
    [0] => one
    [1] => two
    [2] => three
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
		
		$oPath = $this->regGet( 'router.path' );
		// or: $oPath = Geko_App::get( 'router.path' );
		
		$this
			->setResponseValue( 'leftovers', $this->getLeftovers() )
			->setResponseValue( 'leftovers2', $oPath->getLeftovers() )
		;
		
	}
	
}
```

**Result:**

```
{
	"context": "service",
	"leftovers": [ "foo", "bar", "baz" ],
	"leftovers2": [ "foo", "bar", "baz" ],
	"status": 999
}
```


What if our Service class is something like `Srv_FooBar_Baz`?

* `http://somedomain.com/somedir/srv/foo-bar/baz/three/four/five/?_action=some_stuff`
* `http://somedomain.com/somedir/srv/foo-bar/baz/some_stuff/three/four/five/`

The result from `getLeftovers()` will yield the "leftover" path fragments after the best matched Service class is found. If the process is incorporated in the path, it is not included in the left over parameters.

```
Array
(
    [0] => three
    [1] => four
    [2] => five
)
```


