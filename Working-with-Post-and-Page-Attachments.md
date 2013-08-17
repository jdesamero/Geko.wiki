In the `functions.inc.php`, initialize the Gloc_Post_Meta and/or Gloc_Page_Meta classes

```php
<?php
...
Gloc_Post_Meta::getInstance()->init();
Gloc_Page_Meta::getInstance()->init();

```

## Page Meta

```php
// hello
```

## Post Meta

```php
<?php

class Gloc_Post_Meta extends Geko_Wp_Post_Meta
{
	...

}
```


