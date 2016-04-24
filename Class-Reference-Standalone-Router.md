[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

The Router class (`Geko_Router`), in very basic terms, implements URL rewriting logic. The current URL is parsed (the path, in particular), and depending on its component values, executes the matched route, which is represented by [`Geko_Router_Route`](Class-Reference-Standalone-Router-Route) objects.

Route instances are added via the `addRoute()` method. The Router instance goes through each route, which executes code that analyzes the current path. If the route is able to handle the path, then it goes off an executes its business logic and terminates the iteration. If not, then the route iteration sequence continues until a match is found.

> **Tip:** The order in which routes are added is important, as this will effect how a path is ultimately evaluated. Typically, the last route is the default, but you may further manipulate the ordering of routes using [priority values](Class-Reference-Standalone-Router#addroute-method).

```php
<?php

$oRouter = new Geko_Router();
$oRouter
	
	->addRoute( new Geko_Router_Route_File() )
	->addRoute( new Geko_Router_Route_Service() )
	->addRoute( new Geko_Router_Route_Layout() )		// default
	
	->run()
;

```

## Accessor Methods

(Content to come...)


## `addRoute()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oRoute` | `Geko_Router_Route` (required) | The Route object instance. | |
| `$iPriority` | Integer (optional, default value: `1000`) | Determines the execution priority of the route, in ascending order. | |
| `$sKey` | String (optional, default value: `NULL`) | String identifier for the route. If not supplied, the class of the Route object is used. | |

## `getPath()` Method

This method has no arguments. Returns an instance of `Geko_Router_Path`.
