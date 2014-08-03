The Bootstrap class is in functions.inc.php

```php
<?php

// get "db" component
$oDb = Geko_Wp::get( 'db' );
$oDb = Geko::get( 'db' );

// works on Geko_Wp_Layout class
$oDb = $this->regGet( 'db' );

...
```
