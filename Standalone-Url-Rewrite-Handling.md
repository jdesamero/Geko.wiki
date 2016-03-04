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

The result from `$oRouter->getPathItems()` will be all the path fragments right after the application URL (which is basically the value of the constant `GEKO_STANDALONE_URL`).

```
Array (
    [0] => foo
    [1] => bar-baz
    [2] => quux
    [3] => one
    [4] => two
    [5] => three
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

The result from `$oRouter->getPathItems()` will be all the path fragments right after the application URL (which is basically the value of the constant `GEKO_STANDALONE_URL`). Note that results may vary, depending on whether the process is made part of the URL.

* `http://somedomain.com/somedir/srv/foo-bar/baz/three/four/five/?_action=some_stuff`

```
Array (
    [0] => foo-bar
    [1] => baz
    [2] => three
    [3] => four
    [4] => five
)
```

* `http://somedomain.com/somedir/srv/foo-bar/baz/some_stuff/three/four/five/`

```
Array (
    [0] => foo-bar
    [1] => baz
    [2] => some_stuff
    [3] => three
    [4] => four
    [5] => five
)
```
