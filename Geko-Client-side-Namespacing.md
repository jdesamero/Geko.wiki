[Main](/jdesamero/Geko/wiki) → [Client-side Reference](Geko-Client-side-Reference)

The PHP classes in the Geko Framework are structured in a sort of of hierarchy, and for consistency, the same is applied to Javascript functionality where applicable (or at least attempts are made to do so).

The theory around this is as follows, say you have a class `Gloc_FooBar_Baz`. If there is very specific Javascript functionality associated with it, it would be through some Javascript object `Gloc.FooBar.Baz`. So in an actual Javascript file:

```javascript
...

Gloc.FooBar.Baz.doSomeStuff( ... );

...
```

The Geko Framework provides a facility to allow for creating the name-spaced object structure above. This is accomplished using the `Geko` Javascript object (`register.xml` id: `geko`).

So, to name-space something like `Geko_SomeThing_Cool`, you would use the `Geko.setNamespace()` method:

```javascript
...

Geko.setNamespace( 'SomeThing.Cool', {

	'doStuff': function( oArgs ) {
		// add functionality here
		...
	}

} );

...

```

It would be then used like so:

```javascript
...

Geko.SomeThing.Cool.doStuff( ... );

...
```

## Specify Another Primary Namespace

The primary namespace for above is `Geko`, but how would a new namespace be implemented, such as `Gloc`? It is accomplished simply using the following code:

```javascript
...

var Gloc = {
		
	setNamespace: function() {
		Geko._setNamespace.apply( Gloc, arguments );
	}
		
};

...
```

We can now use that to name-space `Gloc.FooBar.Baz`, like so:

```javascript
...

Gloc.setNamespace( 'FooBar.Baz', {

	'doSomeStuff': function( oArgs ) {
		// add functionality here
		...
	}

} );

...
```

> **Tip:** The primary namespace object always is used to set new hierarchies, not the subs. So, in the above example ``Gloc.FooBar.setNamespace( ... )`` is not going to work.
