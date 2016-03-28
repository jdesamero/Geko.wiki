[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

We learned in previous tutorials how the Geko Framework [inflects](Geko-Framework-Features#inflection) a given URL and checks to for a matching [Layout](Standalone-Create-a-Page#inflection) or [Service](Standalone-Define-a-Service-Class#inflection) class.

This is actually accomplished via the [Router class](Class-Reference-Standalone-Router). Layout and Service classes have corresponding Routes ([`Geko_App_Router_Route_Layout`](Class-Reference-Standalone-Router-Route#geko_router_route_layout-class) and [`Geko_App_Router_Route_Service`](Class-Reference-Standalone-Router-Route#geko_router_route_service-class) respectively) that are executed based on the properties of the current URL.

A portion of the URL path will correspond to Layout or Service class, but what happens to the rest of the path items? The Geko Framework provides access to the remainder or "leftovers" of the path, which we can use as query parameters.

## Layout Class

Take the following example URL: `http://somedomain.com/somedir/thing/foo/bar/baz/`. This resolves to the `Tmpl_Thing` layout class. The portion of the URL `foo/bar/baz` is treated as leftovers, and is accessible in the Layout class via the `getLeftovers()` method. The method splits the leftover path using the path separator (`/`) and returns an array.

```php
<?php

class Tmpl_Thing extends Gloc_Layout
{
	...
	
	public function echoContent() {
		
		print_r( $this->getLeftovers() );
		
	}
	
}
```

**Result:**

```
Array (
    [0] => foo
    [1] => bar
    [2] => baz
)
```

For a slightly more complex example, let's look at the URL: `http://somedomain.com/somedir/foo/bar-baz/quux/one/two/three/`. It will resolve to the Layout class `Tmpl_Foo_BarBaz_Quux`, if it exists. The leftover portion of the URL is then `one/two/three`.

```
Array (
    [0] => one
    [1] => two
    [2] => three
)
```

If we had a hypothetical class `Tmpl_Foo_BarBaz_Quux_One`, it will take precedence on `Tmpl_Foo_BarBaz_Quux` and the leftover path will be `/two/three`.

```
Array (
    [0] => two
    [1] => three
)
```

## Service Class

Let's take an example URL that resolves to a Service class: `http://somedomain.com/somedir/srv/thing/foo/bar/baz/?_action=some_stuff`. The immediate path item after the base URL is `srv`. A service class `Srv_Thing` has been implemented, so this URL resolve to it. It additionally has an `_action` query string value of `some_stuff`, which is inflected to `processSomeStuff()`, which is the action method that is executed.

As with the Layout class, the Service class also implements a `getLeftovers()` method, and the leftover portion of the URL in this example is `foo/bar/baz`.

```php
<?php

//
class Srv_Thing extends Gloc_Service
{
	...
	
	public function processSomeStuff() {
		
		$this->setResponseValue( 'leftovers', $this->getLeftovers() );
		
	}
	
}
```

**Result:**

```
{
	"context": "service",
	"leftovers": [ "foo", "bar", "baz" ],
	"status": 999
}
```

A URL that resolves to a Service class may take another form, in which the `_action` is not provided. In this case, it is assumed that the action method is the path item immediately after the part of the path that corresponds to the matching Service class, and the rest become the leftovers. So, the URL `http://somedomain.com/somedir/srv/thing/some_stuff/foo/bar/baz/` is basically the equivalent of the example above. Makes for prettier URLs, if you prefer.

Let's do a slightly more complex example: `http://somedomain.com/somedir/srv/foo-bar/baz/three/four/five/?_action=some_stuff`. This will resolve to the Service class `Srv_FooBar_Baz` if it exists. The leftover portion of the path is `three/four/five`, and it's equivalent to `http://somedomain.com/somedir/srv/foo-bar/baz/some_stuff/three/four/five/`.

```
...
	"leftovers": [ "three", "four", "five" ]
...
```

## The `Geko_Router_Path` Object

In the Geko Framework, the current URL is parsed and routed to a matching handler, whether it be a Layout, Service, or some other class. An instance of [`Geko_Router_Path`](Class-Reference-Standalone-Router-Path) is actually responsible for parsing the URL path and actually holds the path leftovers.

The [global instance](Class-Reference-Bootstrap#standalone-deployment) of the Path object is accessible via `Geko_App::get()` using the `router.path` key.

```php
$oPath = Geko_App::get( 'router.path' );

// or within a Layout or Service class
$oPath = $this->regGet( 'router.path' );

$oPath->getLeftovers();

```

The `getLeftovers()` method of a Layout or Service class is simply a convenience method to `$oPath->getLeftovers()`.
