Entity and query classes can be likened to the model/collection paradigm for MVC frameworks. It provides a true object-oriented way of working with Wordpress posts, pages, categories, etc.

## Index

* [[Working with Wordpress Posts|Entity and Query Classes#working-with-wordpress-posts]]
* [[Method Naming Conventions|Entity and Query Classes#method-naming-conventions]]
* [[Standard Entity and Query Classes|Entity and Query Classes#standard-entity-and-query-classes]]
* [[Entity Object Methods|Entity and Query Classes#entity-object-methods]]
* [[Query Object Methods|Entity and Query Classes#query-object-methods]]

Back to [Home](/jdesamero/Geko/wiki)

## Working with Wordpress Posts

_For background, see [Wordpress: The Loop](http://codex.wordpress.org/The_Loop)._

Below is some code, using standard Wordpress functions, that displays posts that excludes certain categories.

```php
<?php query_posts( $query_string . '&cat=-3,-8' ); ?>

<?php if ( have_posts() ): ?>

	<?php while ( have_posts() ) : the_post(); ?>
	
		<div class="post">
			
			<!-- Display the Title as a link to the Post's permalink. -->
			<h2><a href="<?php the_permalink(); ?>" rel="bookmark" title="Permanent Link to <?php the_title_attribute(); ?>"><?php the_title(); ?></a></h2>
			
			<!-- Display the date (November 16th, 2009 format) and a link to other posts by this posts author. -->
			<small><?php the_time( 'F jS, Y' ); ?> by <?php the_author_posts_link(); ?></small>
			
			<div class="entry">
				<?php the_content(); ?>
			</div>
			
			<p class="postmetadata">Posted in <?php the_category( ', ' ); ?></p>
			
		</div>   <!-- closes the first div box -->
	
	<?php endwhile; ?>
	
<?php else: ?>
	
	<p>Sorry, no posts matched your criteria.</p>

<?php endif; ?>
```

The example below performs the same functionality above, but instead uses entity and query classes.

```php
<?php $aPosts = new Geko_Wp_Post_Query( $query_string . '&cat=-3,-8' ); ?>

<?php if ( $aPosts->count() > 0 ): ?>

	<!-- $oPost is an instance of Geko_Wp_Post -->
	<?php foreach ( $aPosts as $oPost ):
		$oAuthor = $oPost->getAuthor();
		?>
	
		<div class="post">
			
			<!-- Display the Title as a link to the Post's permalink. -->
			<h2><a href="<?php $oPost->echoUrl(); ?>" rel="bookmark" title="Permanent Link to <?php $oPost->escechoTitle(); ?>"><?php $oPost->echoTitle(); ?></a></h2>
			
			<!-- Display the date (November 16th, 2009 format) and a link to other posts by this posts author. -->
			<small><?php $oPost->echoDateTimeCreated( 'F jS, Y' ); ?> by <?php $oAuthor->echoLink(); ?></small>
			
			<div class="entry">
				<?php $oPost->echoTheContent(); ?>
			</div>
			
			<p class="postmetadata">Posted in <?php  $oPost->echoCategories(); ?></p>
			
		</div>   <!-- closes the first div box -->
	
	<?php endforeach; ?>
	
<?php else: ?>
	
	<p>Sorry, no posts matched your criteria.</p>

<?php endif; ?>
```
## Method Naming Conventions

In the examples above, there are a number of methods that begin with `echo`, such as `echoTitle()`. There may be instances where you want to manipulate the value further. You can use a corresponding `get` method to accomplish this. Using `echoTitle()` as an example, you can do the following:

```php
<?php
...
echo strtoupper( $oPost->getTitle() );
...
```

For convenience, you can use methods that begin with `escecho` and `escget` when outputting HTML attributes.

```php
<a href="..." title="Link to <?php $oPost->escechoTitle(); ?>">...</a>
<a href="..." title="Link to <?php echo strtoupper( $oPost->escgetTitle() ); ?>">...</a>
```

## Standard Entity and Query Classes

_For background, see [Wordpress: Database Description](http://codex.wordpress.org/Database_Description)._

There are a number of entity and query classes which correspond to the various Wordpress database tables. These classes provide a uniform way to work with this data.

| Wordpress Table | Entity Class | Query Class |
| --- | --- | --- |
| `wp_posts`, `wp_postmeta` | `Geko_Wp_Post` | `Geko_Wp_Post_Query` |
| `wp_posts`, `wp_postmeta` | `Geko_Wp_Page` | `Geko_Wp_Page_Query` |
| `wp_posts`, `wp_postmeta` | `Geko_Wp_Media` | `Geko_Wp_Media_Query` |
| `wp_terms`, `wp_term_taxonomy` | `Geko_Wp_Category` | `Geko_Wp_Category_Query` |
| `wp_terms`, `wp_term_taxonomy` | `Geko_Wp_Tag` | `Geko_Wp_Tag_Query` |
| `wp_users`, `wp_usermeta` | `Geko_Wp_User` | `Geko_Wp_User_Query` |
| `wp_users`, `wp_usermeta` | `Geko_Wp_Author` | `Geko_Wp_Author_Query` |
| `wp_comments`, `wp_commentmeta` | `Geko_Wp_Comment` | `Geko_Wp_Comment_Query` |

The object oriented approach provides an intuitive and consistent manner of working with Wordpress data.

```php
<?php

// a bunch of posts
$aPosts = new Geko_Wp_Post_Query( ... );
foreach ( $aPosts as $oPost ) {
	
	$oPost->echoId();
	$oPost->echoTitle();
	$oPost->echoUrl();
	
	// the categories which the post belongs to
	$aCats = $oPost->getCategories();
	foreach ( $aCats as $oCat ) {
		...
	}
}

// sub-categories belonging to a main category 
$aCats = new Geko_Wp_Category_Query( 'parent=20' );
foreach ( $aCats as $oCat ) {
	$oCat->echoId();
	$oCat->echoTitle();
	$oCat->echoUrl();
}

```

## Entity Object Methods

_(Content to come...)_

## Query Object Methods

_(Content to come...)_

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
