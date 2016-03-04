[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Goal

The goal of this tutorial is to two-fold. First, we're going to look into Service classes and their function in Ajax-based operations. Second, we're also going to look into Entity Record classes, which is an optional relative of the [Entity/Query/Manage classes](Standalone-Define-Entity-Query-Manage-Classes). By implementing an Entity Record class, we give an Entity object [active record](https://en.wikipedia.org/wiki/Active_record_pattern) capabilities.

We'll be following these steps:

1. [Define a Service Class](Standalone-Define-a-Service-Class)
2. [Define `Backstab` Ajax Parameters](Standalone-Define-Backstab-Ajax-Parameters)
3. [Define an Entity Record Class](Standalone-Define-an-Entity-Record-Class)
4. [Implement Client-side "Success" Notification](Standalone-Implement-Client-side-Success-Notification)
5. [Implement Server-side Input Validation](Standalone-Implement-Server-side-Input-Validation)

## Troubleshooting

Test...

For more information see the [Bootstrap Class Section](Class-Reference-Bootstrap#standalone-deployment).

```php
<?php

...

$oBoot->config( array(

	...
	
	// add "allow" rules here to make certain pages public
	'router.auth' => array(
		'rules' => array(
			
			// Makes class "Tmpl_Some_CoolThing" public
			'allow: /some/cool-thing/',
			
			// Makes class "Tmpl_Foo" and nested classes ("Tmpl_Foo_Bar", "Tmpl_Foo_Bar_Baz", etc.) public
			'allow: /some/foo/*'
			
		)
	),

	...

) )->init()->run();

```

<table><tr><td>
<b>Previous Topic:</b> [[4.6. Implement status Functionality|Standalone-Implement-status-Functionality]]
</td><td>
<b>Next Topic:</b> [[5.1. Define a Service Class|Standalone-Define-a-Service-Class]]
</td></tr></table>