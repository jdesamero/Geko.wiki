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

