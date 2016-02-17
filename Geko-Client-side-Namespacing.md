[Main](/jdesamero/Geko/wiki) → [Client-side Reference](Geko-Client-side-Reference)

The PHP classes in the Geko Framework are structured in a sort of of hierarchy, and for consistency, the same is applied to Javascript functionality where applicable (or at least attempts are made to do so).

The theory around this is as follows, say you have a class `Gloc_FooBar_Baz`. If there is very specific Javascript functionality associated with it, it would be through some Javascript object `Gloc.FooBar.Baz`. So in an actual Javascript file:

```javascript

Gloc.FooBar.Baz.doSomeStuff( ... );

```


