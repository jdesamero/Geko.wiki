Entity and query classes can be likened to the model/collection paradigm for MVC frameworks.

## Working with Wordpress Posts

_For background, see [Wordpress: The Loop](http://codex.wordpress.org/The_Loop)._

Output a list of posts.

```php
<?php if ( have_posts() ) : ?>
	<?php while ( have_posts() ) : the_post(); ?>
		<!-- do stuff ... -->
	<?php endwhile; ?>
<?php endif; ?>
```
