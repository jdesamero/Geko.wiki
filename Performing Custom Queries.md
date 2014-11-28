Geko's Query class allows you to make specific queries on data, posts, pages, and users from the front-end. Several query functions are built into the WordPress core - for example, the query that returns all posts of a category in `category.php`, or of that which returns posts based on a keyword from `search.php`. Based on the template class name, the query class knows to perform a query for a particular category selected. 

Using Geko’s Query class, it is possible to append custom query parameters to the Wordpress base query for pages, posts, or users. This is particularly helpful in cases where posts/pages/users need to be filtered or excluded from a query. 

Location:
`includes/library/Gloc/[ Page / Post / User ]/Query.php`

Inside the base Query class, custom queries must be defined inside `modifyQuery(  $oQuery, $aParams )`:

```php
public function modifyQuery(  $oQuery, $aParams ) {
	global $wpdb;
	$oQuery = parent::modifyQuery( $oQuery, $aParams );
	$sPmPrefix = Gloc_[Post]_Meta::getInstance()->getPrefixForDoc();
}
```

Defining your custom query using `$oQuery` in this function will append it to the general page/post/user query, opposed to overriding it. 
`modifyQuery()`’s second argument, `$aParams` allows you to pass any data you need from your template file to the query, by defining that parameter in the template file:

```php
$aParams = array(
	‘paged’ => get_query_var( ‘paged’ ),
	‘posts_per_page’ => 6,
	// etc
	‘foo’ => TRUE,
	‘bar’ => $_GET[ ‘bar’ ]
); 
```

A parameter from the template file needs to be tested against inside `modifyQuery()` so Query.php knows when to fire the query:

```php
if ( $aParams[ ‘foo’ ] ) {

	$oQuery…
}
```

Thus, the query will only be executed if the page has ‘foo’ defined as `TRUE` in its params.

The query syntax is a combination of PHP and SQL. An example in which a meta field was being queried would appear like so:

```php
$oQuery
	->joinLeft( $wpdb->postmeta, ‘alias’ )
		->on( ‘alias.post_id = p.ID’ )
		->on( 'alias.meta_key = ?', sprintf( '%sfoo_bar', $sPmPrefix ) )
		
->where( ‘-- any SQL “where” arguments’ )
;

return $oQuery;
```

This syntax automatically inserts table prefixes (for example, `wp_`), allows for aliasing of tables and columns, and allows for multiple statements for complex queries.
