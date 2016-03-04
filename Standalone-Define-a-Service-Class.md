[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development) → [Save Submitted Form Data](Standalone-Save-Submitted-Form-Data)

## Set Up Service Class

So, what is a Service class? A [Service Class](Class-Reference-Service) is used to process submitted input data (typically `$_POST` or `$_REQUEST`) and return an output, typically JSON formatted data. This in turn is returned as a Javascript object in your Ajax success handler method in the Backstab family setup.

## Inflection

In this tutorial, when we submit our form, the URL of the Ajax request is `http://somedomain.com/somedir/srv/thing/?_action=update`. The `srv/thing` portion of the URL is [inflected](Geko-Framework-Features#inflection) and resolves to the Service class `Srv_Thing`, which we will implement below.

> **Tip:** This is very similar to how a URL resolves to a [Layout class](Standalone-Create-a-Page#inflection). The difference is the `srv` path fragment that immediately follows the application URL. This denotes that we're interested in a Service class. If not present, it is assumed that we're trying to resolve a Layout class.

## Trigger `process*()` Method

The value of the `_action` `GET` parameter, is also inflected and resolves to a Service class method `processUpdate()`. So, in a nutshell, going to the URL `http://somedomain.com/somedir/srv/thing/?_action=update` triggers the `Srv_Thing::processUpdate()` method.

In the `process*()` method we implement, we can then do whatever processing we need to do on the `$_POST` or `$_REQUEST` data, such as save values to the database. For now, we'll keep things simple and call the `setResponseValue()` method, which takes two arguments: key and value. This basically populates an associative array in the Service object, which ultimately gets encoded and output as JSON data.

In the example below, we're passing back `$_REQUEST` as `request`, and arbitrary data ("abc 123") as `testing` in our [JSON output](Standalone-Define-a-Service-Class#test-the-ajax-request).

```php
<?php

//
class Srv_Thing extends Gloc_Service
{
	
	const STAT_SUCCESS = 1;
	
	const STAT_ERROR = 999;


	//
	public function processUpdate() {
	
		$this
			->setResponseValue( 'request', $_REQUEST )
			->setResponseValue( 'testing', 'abc 123' )
		;
		
	}
	
}

```

> **Tip:** A Service class can be set up or configured to output other forms of data, such as XML or even file output data (`Content-Disposition: attachment; filename="..."`).


<table><tr><td>
<b>Previous Topic:</b> [[5. Save Submitted Form Data|Standalone-Save-Submitted-Form-Data]]
</td><td>
<b>Next Topic:</b> [[5.2 Define Backstab Ajax Parameters|Standalone-Define-Backstab-Ajax-Parameters]]
</td></tr></table>