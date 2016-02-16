[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Class Reference Wordpress Management](Class-Reference-Wordpress-Management)

The points system API is handled by the `Geko_Wp_Point*` classes.

| Class | Description |
| --- | --- |
| `Geko_Wp_Point` | Entity class that has the information on when a point was awarded, its value, and to which user. |
| `Geko_Wp_Point_Query` | Corresponding query class for `Geko_Wp_Point` |
| `Geko_Wp_Point_Meta` | Attach meta-data corrsponding to a point, such as the "id" of a post, user, cforms submission, etc. |
| `Geko_Wp_Point_Manage` | Corresponding management class for `Geko_Wp_Point` |
| `Geko_Wp_Point_Operation` | Provides an interface for manually award/deduct points from a user. |
| `Geko_Wp_Point_Event` | Entity class that handles the "rules" for awarding points, like the point value of a particular action, and how often the action is allowed. |
| `Geko_Wp_Point_Event_Query` | Query class for `Geko_Wp_Point_Event` |
| `Geko_Wp_Point_Event_Manage` | Management class for `Geko_Wp_Point_Event` |

## Point Events

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/point_event_listing.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_event_listing.png" width="277" /></a> | <a href="http://dev.geekoracle.com/wiki_images/Geko/point_event_details.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_event_details.png" width="277" /></a> |
| :---: | :---: |
| __Listing Page__ | __Details Page__ |

</center>

Description of point event options:

| Field Name | Type | Description |
| --- | --- | --- |
| __Value__ | text field | Number of points earned for the particular event (integer) |
| __Meta Keys__ | textarea | Specify a list of comma-separated metadata keys that is used to determine the uniqueness of the awarded point. In a hypothetical scenario, a user earns points by submitting a story. The metadata might be the "id" to a corresponding a cforms submission. |
| __Requires Approval__ | checkbox | The point must first be approved before being awarded to the user. |
| __One-Time Only__ | checkbox | The point will be awarded for one time only for the particular point event |
| __Max Times__ | text field | The maximum number of allowed times a user can be awarded points for the particular point event. |
| __Time Limit__ | text field/droplist combo | This mechanism allows for rules allowing a user to get awarded _n_ times for the given time limit. In a hypothetical scenario, a user may earn points by voting once per day. |
| __Arbitrary Points__ | checkbox | Award a variable number of points to the user. |
| __Deduct Points__ | checkbox | The point value is deducted from the user instead. |

## Point Status

Points that require approval will have an initial status of "Not Reviewed". It can the be marked as either "Approved" or "Denied". 
Only "Approved" points and points not requiring approval will be counted towards the users total points.

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/point_listing.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_listing.png" width="277" /></a> | <a href="http://dev.geekoracle.com/wiki_images/Geko/point_approval.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_approval.png" width="277" /></a> |
| :---: | :---: |
| __Listing Page__ | __Approval Page__ |

</center>

## Awarding/Deducting Points

Awarding/deducting points to/from a user can be done manually, via the Wordpress admin backend, or programatically.

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/point_adjustments.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_adjustments.png" width="277" /></a> |
| :---: |
| __Point Adjustments__ |

</center>

Use the `awardPoints()` method of the `Geko_Wp_Point_Manage` class to award points to a user programatically. The method 
takes an associative array as an argument, with the following possible values:

| Parameter | Type | Necessity | Description |
| --- | --- | --- | --- |
| `user_id` | int | required† | The user id of a Wordpress user. |
| `email` | string | required† | The email of a Wordpress user. |
| `point_event_slug` | string | required | The slug of a point event. |
| `point_value` | int | optional | Specify if providing an arbitrary point value. |
| `meta` | associative array | optional | Meta-data associated with the awarded point. |
| `comments` | string | optional | Comments associated with the awarded point. |

†Either `user_id` or `email` can be provided, doesn't have to be both.

```php
<?php
...

// get instance of point management class
$oPtMng = Geko_Wp_Point_Manage::getInstance();

// specify parameters for awarding the points
$aPoints = array(
	'user_id' => ... ,
	'point_event_slug' => ... ,
	'point_value' => ... ,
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

| Action | Point Event Slug | Usage |
| --- | --- | --- |
| Redeem Points | `redeem` | Use when points are used towards a product purchase |
| Deduct Points | `deduct` | Used to arbitrarily adjust a user's points for whatever reason |
| Award Points | `award` | Used to arbitrarily adjust a user's points for whatever reason |

## Get Current Points

Use the `getPoints()` method of the `Geko_Wp_Point_Manage` class get how many points are currently awarded 
to a user. You can specify either a Wordpress user id or email as a value.

```php
<?php
...

// get instance of point management class
$oPtMng = Geko_Wp_Point_Manage::getInstance();

$iUserId = ... ;

// returns the current points the user has, or FALSE if an invalid user id or email is provided
$mRes = $oPtMng->getPoints( $iUserId );
// or
// $mRes = $oPtMng->getPoints( $sEmail );

if ( FALSE === $mRes ) {
	// invalid user id or email was given
} else {
	// the number of points the user has
	echo $mRes;
}

```

## Get Point Event Value

You can use a shortcode on a post or page content:

> Sign up now and get [pointevent slug="sign-up"] Free Progressive Points to put towards awesome rewards!

**Result:**

> Sign up now and get 1000 Free Progressive Points to put towards awesome rewards!

If hard coding in a `.php` script:

```php
<?php
...
echo 'Submit story has ' . Geko_Wp_Point_Event::getPointValue( 'story-submission' ) . ' points' );
```

**Result:**

> Submit story has 20 points

## Related Enumerations

There are two related enumerations to the points system, that can be accessed using `Geko_Wp_Enumeration_Query::getSet( ... )`. 
The slugs of the enumerations are:

* `geko-point-status`
* `geko-point-award-error`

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
