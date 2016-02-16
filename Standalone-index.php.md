[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

```php
<?php

require_once( 'config.inc.php' );
require_once( sprintf( '%s/standalone.inc.php', GEKO_CORE_ROOT ) );

Geko_Loader::addIncludePaths( sprintf( '%s/library', GEKO_TEMPLATE_PATH ) );

$oBoot = Gloc_Bootstrap::getInstance();

$oBoot->config( array(
	
	...
	
) )->init()->run();

```