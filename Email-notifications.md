The Geko email notification system provides a Wordpress backend interface that allows you to configure parameters, such as subject, body, default recipients, formatting, etc., which is represented by the `Geko_Wp_EmailMessage` class. Once configured, the slug or id is used to instantiate `Geko_Wp_EmailMessage_Delivery` which handles the actual delivery of the email.

The email notification system API is handled by the `Geko_Wp_EmailMessage*` classes.

* `Geko_Wp_EmailMessage` - Entity class that has the information on when a point was awarded, its value, and to which user.
* `Geko_Wp_EmailMessage_Query` - Corresponding query class for `Geko_Wp_EmailMessage`
* `Geko_Wp_EmailMessage_Manage` - Corresponding management class for `Geko_Wp_EmailMessage`
* `Geko_Wp_EmailMessage_Delivery` - Class that handles actual sending of notifications.


## Setting-up Email Notifications

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/email_notification_listing.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/email_notification_listing.png" width="277" /></a> | <a href="http://dev.geekoracle.com/wiki_images/Geko/email_notification_details.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/email_notification_details.png" width="277" /></a> |
| :---: | :---: |
| __Listing Page__ | __Details Page__ |

</center>

## Formatting

The email notification can be formatted as plain text, HTML, or both. When using the HTML option, line breaks (`<br />`) and paragraph (`<p></p>`) tags are applied automatically. But if you want to explicitly set line breaks and paragraph tags, then check the "Body HTML is Raw" option and not auto-formatting will be applied.

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/email_notification_formatting.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/email_notification_formatting.png" width="277" /></a> |
| :---: |
| __Select Plain Text or HTML Formatting__ |

</center>


## Recipients

Recipients of the notification can be set in two ways: 1) from the management interface, and 2) programmatically.

Setting the "default recipients" via the management interface is used when the intended recipients of the notification is known and constant, such as for admin notifications. This is done by calling the `addRecipient()` or `addRecipients()` on the `Geko_Wp_EmailMessage_Delivery` instance.

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/email_notification_default_recipients.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/email_notification_default_recipients.png" width="277" /></a> |
| :---: |
| __Default Recipients__ |

</center>

The programmatic method is used when the recipient is not known beforehand, such as for welcome and registration notifications.

```php
<?php
...

$oDeliverMail = new Geko_Wp_EmailMessage_Delivery( ... );
$oDeliverMail->addRecipient( $sEmail, $sFullName );

// $sFullName can be omitted

```

The object instance implements a _fluent interface_, and multiple recipients can be added as follows:

```php
<?php
...

$oDeliverMail
	->addRecipient( $sEmail1, $sFullName1 )
	->addRecipient( $sEmail2, $sFullName2 )
	->addRecipient( $sEmail3, $sFullName3 )
;

```

The `addRecipients()` method takes an array as an argument, so you can easily specify an arbitrary number of recipients.

```php
<?php
...

$oDeliverMail->addRecipients( array(
	array( $sEmail1, $sFullName1 ),
	array( $sEmail2, $sFullName2 ),
	array( $sEmail3, $sFullName3 ),
	$sEmail4				// email only, no name
) );

```

## Placeholder Replacements

Placeholder values can used in the subject and body fields of the email notification. A placeholder begins with two hash symbols, followed by the placeholder name, and then ends with two hash symbols (eg: `##placeholder_name##`).

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/email_notification_placeholders.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/email_notification_placeholders.png" width="277" /></a> |
| :---: |
| __Specify Placeholder Values__ |

</center>

The value can then be set by calling the `setMergeParam()` or `setMergeParams()` method on the `Geko_Wp_EmailMessage_Delivery` instance.

```php
<?php
...

$oDeliverMail = new Geko_Wp_EmailMessage_Delivery( ... );
$oDeliverMail->setMergeParam( 'first_name', 'John' );

```

The object instance implements a _fluent interface_, and multiple recipients can be added as follows:

```php
<?php
...

$oDeliverMail
	->setMergeParam( 'first_name', 'John' )
	->setMergeParam( 'last_name', 'Smith' )
	->setMergeParam( 'city', 'Toronto' )
;

```

The `setMergeParams()` method takes an associative array as an argument, so you can easily specify an arbitrary number of values.

```php
<?php
...

$oDeliverMail->setMergeParams( array(
	'first_name' => 'John',
	'last_name' => 'Smith',
	'city' => 'Toronto'
) );

```

__NOTE:__ The beginning and ending hash marks should not be included when using the `setMergeParam()` or `setMergeParams()` function.

### Auto-Placeholders

Below is a list of some auto-placeholders:

<table><tr><td valign="top">
<ul>
<li><pre>__sender_email</pre></li>
<li><pre>__sender_name</pre></li>
<li><pre>__recipient_email</pre></li>
<li><pre>__recipient_name</pre></li>
<li><pre>__bloginfo_url</pre></li>
<li><pre>__bloginfo_name</pre></li>
<li><pre>__bloginfo_description</pre></li>
</ul>
</td><td valign="top">
<ul>
<li><pre>__bloginfo_admin_email</pre></li>
<li><pre>__bloginfo_stylesheet_url</pre></li>
<li><pre>__bloginfo_stylesheet_directory</pre></li>
<li><pre>__bloginfo_template_url</pre></li>
<li><pre>__bloginfo_template_directory</pre></li>
<li><pre>__bloginfo_server</pre></li>
</ul>
</td></tr></table>

## Sending the Notification

Once the recipients and placeholders have been set up, the `send()` method can be called on the `Geko_Wp_EmailMessage_Delivery` instance to send out the notification.

```php
<?php
...

$oDeliverMail->send();

```

An exception will be triggered if the notification cannot be sent.

```php
<?php
...

try {
	$oDeliverMail->send();
} catch ( Exception $e ) {
	// failed to send notification
}

```

## A Full Example

Below is a full example showing two notification messages being sent, one to the person filling up a hypothetical form, and the other notifying an admin that someone just registered.

```php
<?php
...

try {
	
	// values for $sEmail, $sFirstName and $sLastName might come from a form submission
	$oDeliverMail = new Geko_Wp_EmailMessage_Delivery( 'activate-account-notification' );
	$oDeliverMail
		->addRecipient( $sEmail, $sFirstName . ' ' . $sLastName )
		->setMergeParams( array(
			'first_name' => $sFirstName,
			'last_name' => $sLastName,
			'activation_link' => get_bloginfo( 'url' ) . '/login/activate-account/?key=' . $sActivationKey
		) )
		->send()
	;
	
	$oDeliverMail = new Geko_Wp_EmailMessage_Delivery( 'admin-user-register-notification' );
	$oDeliverMail
		->setMergeParams( array(
			'user_profile_link' => get_bloginfo( 'url' ) . '/wp-admin/user-edit.php?user_id=' . $iUserId
		) )
		->send()
	;
	
	// emails were sent okay
	...
	
} catch ( Zend_Mail_Transport_Exception $e ) {
	
	// failed to send emails
	...
	
}

```

