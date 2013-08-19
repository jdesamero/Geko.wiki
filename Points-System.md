The points system API is handled by the `Geko_Wp_Point*` classes.

* `Geko_Wp_Point` - Entity class that has the information on when a point was awarded, its value, and to which user.
* `Geko_Wp_Point_Query` - Corresponding query class for `Geko_Wp_Point`
* `Geko_Wp_Point_Meta` - Attach meta-data corrsponding to a point, such as the "id" of a post, user, cforms submission, etc.
* `Geko_Wp_Point_Manage` - Corresponding management class for `Geko_Wp_Point`
* `Geko_Wp_Point_Operation` - Provides an interface for manually award/deduct points from a user.
* `Geko_Wp_Point_Event` - Entity class that handles the "rules" for awarding points, like the point value of a particular action, and how often the action is allowed.
* `Geko_Wp_Point_Event_Query` - Query class for `Geko_Wp_Point_Event`
* `Geko_Wp_Point_Event_Manage` - Management class for `Geko_Wp_Point_Event`

## Awarding/Deducting Points

Use the `awardPoints()` method of the `Geko_Wp_Point_Manage` class to award points to a user. The method 
takes an associative array as an argument, with the following possible values:

* `user_id` _(int)_ or `email` _(string)_ - 
* `point_event_slug` _(string)_ - 
* `point_value` _(int)_ - 
* `meta` _(associative array)_ - 
* `comments` _(string)_ - 

```php
<?php
...

// get instance of point management class
$oPtMng = Geko_Wp_Point_Manage::getInstance();

// specify parameters for awarding the points
$aPoints = array(
	'user_id' => ... ,
	'point_event_slug' => ... ,
	'meta' => array( ... )
);

// returns TRUE when successful, and a numerical error code if it fails
$mRes = $oPtMng->awardPoints( $aPoints );

if ( TRUE === $mRes ) {
	// do stuff
} else {
	// point could not be awarded due to error
}

```

## Get Current Points


## Related Enumerations

```php
<?php
...

// 
$mRes = $oPtMng->awardPoints( $aPoints );

if ( TRUE === $mRes ) {
	// do stuff
} else {
	
	$aErrors = Geko_Wp_Enumeration_Query::getSet( 'geko-point-award-error' );
	
	// echo the error
	echo $aErrors->getTitleFromValue( $mRes );
	
}


```
