[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]]

## Class Hierarchy

Both Wordpress and Standalone Geko Framework development utilizes the entity query classes `Geko_Wp_Entity_Query` and `Geko_App_Entity_Query` respectively, which both ultimately inherits from `Geko_Entity_Query`.

| Class | Description | Path |
| --- | --- | --- |
| `Geko_Entity_Query` | Super Class | `.../geko_core/library/Geko/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_Wp_Entity_Query` | Wordpress Sub-class | `.../geko_core/library/Geko/Wp/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | Wordpress Concrete Class | `.../<wordpress-theme-folder>/includes/library/Gloc/*/Query.php` |
| &nbsp;&nbsp;&nbsp;`Geko_App_Entity_Query` | Standalone Sub-class | `.../geko_core/library/Geko/App/Entity/Query.php` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Gloc_*_Query` | Standalone Concrete Class | `.../<standalone-project-folder>/public/library/Gloc/*/Query.php` |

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
