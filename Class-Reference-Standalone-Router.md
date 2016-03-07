[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

The Router class (`Geko_Router`), in very basic terms, implements URL rewriting logic. The current URL is parsed (the path, in particular), and depending on its component values, executes the matched route, which is represented by [`Geko_Router_Route`](Class-Reference-Standalone-Router-Route) objects.

```php
<?php

$oRouter = new Geko_Router();
$oRouter
	
	->addRoute( new Geko_Router_Route_File() )
	->addRoute( new Geko_Router_Route_Service() )
	->addRoute( new Geko_Router_Route_Layout() )
	
	->run()
;

```
