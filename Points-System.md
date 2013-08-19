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

```php
<?php
...

// 
$oPtMng = Geko_Wp_Point_Manage::getInstance();
$mRes = $oPtMng->awardPoints( $aPoints );
if ( TRUE === $mRes ) {
	$this->triggerNotifyMsg( 'm101' );
} else {
	$this->triggerErrorMsg( $mRes );
}

```

## Get Current Points


