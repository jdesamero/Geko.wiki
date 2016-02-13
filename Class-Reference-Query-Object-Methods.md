[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]]

## Class Hierarchy

| Class | Path |
| --- | --- |
| `Geko_Entity_Query` | `.../geko_core/library/Geko/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_Wp_Entity_Query` | `.../geko_core/library/Geko/Wp/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | `.../<wordpress-theme-folder>/includes/library/Gloc/*/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_App_Entity_Query` | `.../geko_core/library/Geko/App/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | `.../<standalone-project-folder>/public/library/Gloc/*/Query.php` |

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
