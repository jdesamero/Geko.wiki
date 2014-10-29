The Query class allows you to make specific queries on the data from the front-end. Several query functions are built into the WordPress core. Such is the case for `category.php`: Based on the template class name, the query class knows to perform a query for a particular category selected. This is also true of `search.php` - it knows to query all posts and pages on a WordPress deployment for the search phrase provided.

Using the Query class, it is also possible to filter the information that is returned in the query. For example, say you don't want confirmation pages for form submission to be returned in search results. This can be achieved by creating a custom query in `includes/library/Gloc/Post/Query.php`. For this example, a custom meta checkbox was created and added to the back-end for all posts and pages that, if checked, signals that the item is not to be searchable. The field is called `no_search`.

Firstly, in `search.php`, you must add a parameter to your post query:

```php
$aPost = $this->newPost_Query( array( 'exclude_no_search' => TRUE ) );
```

The parameter can be called anything you want, but it's good convention to use the meta field name and include the action the query will perform (in this case, `exclude` results that are flagged as `no_search`).

Next, in `Query.php`, you'll add your custom query in the form of an if statement using the parameter name you declared in `search.php`. This should appear above `return $oQuery`:

```php
if ( $aParams[ 'exclude_no_search' ] ) {

}
```

Inside your if statement, you can define the specific query you want to perform on the database. In this case, it would be something like:

```php
$oQuery
    ->joinLeft( $wpdb->postmeta, 'nosearch' )
        ->on( 'nosearch.post_id = p.ID' )
        ->on( 'nosearch.meta_key = ?', sprint( '%sno_search', $sPmPrefix ) )

    ->where( "( nosearch.meta_value IS NULL ) OR ( nosearch.meta_value = 0 ) OR ( nosearch.meta_value = "" ) );
```

Including this will cause the search to exclude results that have a value for the `no_search` meta field. This can easily be expanded upon by adding further `join` or `where` clauses, and the items that should not be searchable are easily managed in WordPress's back-end.