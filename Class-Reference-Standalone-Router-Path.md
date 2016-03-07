[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Router Class](Class-Reference-Standalone-Router)

## Theory of Operation

(Content to come...)

## Accessor Methods

(Content to come...)

### `getLeftovers()` Method

(Content to come...)

### `getPathItems()` Method

**WORK IN PROGRESS**

The result from `$oPath->getPathItems()` will be all the path fragments right after the application URL (which is basically the value of the constant `GEKO_STANDALONE_URL`). Note that results may vary, depending on whether the process is made part of the URL.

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
