[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]]

## Accessor Methods

These methods are used to get data from the `Geko_Entity_Query` instance.

### `gather()` Method

```php
<?php
echo '<br /><br />';
$aItemTypes = new Geko_Wp_Form_ItemType_Query();
var_dump( $aItemTypes->gather( '##Id##' ) );
```

### `implode()` Method

```php
<?php

$aPosts = new Geko_Wp_Post_Query( ... );

// outputs "1, 2, 3 ..."
echo $aPosts->implode( '##Id##' );

// change delimiter to something else, like " | "
// outputs "1 | 2 | 3 ..."
echo $aPosts->implode( array( '##Id##', ' | ' ) );

// Work with multiple fields
echo $aPosts->implode( array( '<a href="##Url##">##Title##</a>', ' | ' ) );

```
