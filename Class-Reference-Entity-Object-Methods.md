[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]]

_(In progress...)_

General

```php
<?php

$oEntity->getSomething();
$oEntity->echoSomething();

$oEntity->getTheSomething();
$oEntity->echoTheSomething();

$oEntity->getDateTimeCreated( 'Y-m-d' );
$oEntity->getDateTimeSomeOther( 'Y-m-d' );

```

Post specific

```php
<?php

$oPost->inCategory( 'some-slug' );
$oPost->inCategory( array( 'some-slug', 'other-slug' ) );

$oPost->getCategories();

```
