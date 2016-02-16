[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

```php
<?php

define( 'GEKO_STANDALONE_BASE', sprintf( '%s/somedir', $_SERVER[ 'HTTP_HOST' ] ) );
define( 'GEKO_STANDALONE_URL', sprintf( 'https://%s', GEKO_STANDALONE_BASE ) );
define( 'GEKO_STANDALONE_PATH', realpath( dirname( __FILE__ ) ) );

define( 'GEKO_TEMPLATE_URL', sprintf( '%s/public', GEKO_STANDALONE_URL ) );
define( 'GEKO_TEMPLATE_PATH', sprintf( '%s/public', GEKO_STANDALONE_PATH ) );

define( 'GEKO_CORE_ROOT', sprintf( '%s/plugins/geko_core', GEKO_STANDALONE_PATH ) );
define( 'GEKO_CORE_URI', sprintf( '%s/plugins/geko_core', GEKO_STANDALONE_URL ) );

define( 'GEKO_DB_HOST', 'localhost' );
define( 'GEKO_DB_USER', 'dbuser' );
define( 'GEKO_DB_PWD', 'secretpass' );
define( 'GEKO_DB_NAME', 'dbname' );
define( 'GEKO_DB_TABLE_PREFIX', 'someapp_' );

```