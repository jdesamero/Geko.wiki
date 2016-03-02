[Main](/jdesamero/Geko/wiki)

## Placeholders

Placeholders in the Geko Framework are string fragments within a larger string and are replaced with an evaluated value where appropriate. This makes for more maintainable and portable code. Geko Framework placeholders will have two hashes (`#`) on both ends (e.g. `##Id##` or `##ThingType##`).

The only characters allowed are:

* lowercase and uppercase letters (`a-z A-Z`)
* dashes (`-`), and
* underscores (`_`)

**Examples:**

| Context | Example Usage |
| --- | --- |
| Database or SQL builder database prefix | `##pfx##table_name` |
| Entity output formatting | `##Id##: ##ThingType## (##foo_bar_baz##)` |
| Constant evaluation | `##geko_template_url##/path/to/some/file.js` |

## Inflection

Discuss: What is inflection? Inflection takes a number of different forms...

TO DO: Something like `<some-url>/srv/some/cool_service/?_action=foo_bar` will trigger `Srv_Some_CoolService::processFooBar()`.

TO DO: Something line `foo.bar_baz.quux` resolves to `Foo_BarBaz_Quux`.

## Class Auto-loading

The class auto-loading functionality of the Geko Framework is based on the [Zend Framework Auto-loader](http://framework.zend.com/manual/1.12/en/zend.loader.autoloader.html). The concept involves having a single class definition per file. The naming conventions of the class file names and folders is directly related to the actual name of the class itself, allowing for classes to be [loaded on the fly](http://framework.zend.com/manual/1.12/en/zend.loader.autoloader.html), rather than using `require_once()/include_once()` functions.

The convention used is that class file names and the directories housing them must be camel-cased. The name of the class corresponds to the directories and file name of the class (minus the `.php`), joined by an underscore (` `). See the table below for some examples:

| File | Class |
| --- | --- |
| `.../library/Geko.php` | `Geko` |
| `.../library/Geko/Foo.php` | `Geko_Foo` |
| `.../library/Geko/Bar/Baz.php` | `Geko_Bar_Baz` |
| `.../library/Geko/Bar/SomeThing.php` | `Geko_Bar_SomeThing` |

The resolution of a class depends on the currently loaded include paths. In the example above, the `.../library/` directory is a registered include path.

> **Tip:** You can uses the `Geko_Loader::addIncludePaths()` to register your own include paths.

<!--- -->

> **Tip:** A prefix or namespace such as `Geko_` and `Gloc_` must be registered in order to resolve properly. This is handled automatically by the Geko Framework, so no further action is required on your end. To register your own prefix, you must use the `Geko_Loader::registerNamespaces()`. Other namespaces that already registered by the framework are: `GekoTest_`, `GekoX_`, `Tmpl_`, `Srv_`, `phpQuery_`, `PEAR_`, `Console_`, `OLE_`, `Spreadsheet_`, and `WideImage_`.

## Dynamic Class Resolution

Dynamic class resolution allows for great flexibility in utilizing existing classes in the Geko Framework, while also allowing for them to be sub-classed if desired. Using hard-coded class names will paint you into a corner, and can be problematic if you decide to change your mind later on. So, in some ways, this lets you future-proof your code.

The general idea behind this is as follows, say you want to instantiate a class called `Thing`. Dynamic class resolution will see if the class exists, and if not, is then prefixed until a matching class is found. First, it starts with `Gloc_`, and then `Geko_Wp_` for a Wordpress deployment, and `Geko_App_` for a standalone deployment, and finally `Geko_`.

The order of resolution for `Thing` would be something like:

`Thing` → `Gloc_Thing` → `Geko_Wp_Thing` or `Geko_App_Thing` → `Geko_Thing` → Finally, give up silently if no matching class is found

The key here is the order of precedence, which essentially starts with the most specific case, and then will attempt to fall back onto more general classes:

| Prefix | Description |
| --- | --- |
| (none) | Try exact name of class. |
| `Gloc_` | Prefix of local project class hierarchy. |
| `Geko_Wp_` or `Geko_App_` | Class hierarchy specific to Wordpress or Standalone deployment |
| `Geko_` or `Geko_` | Main Geko Framework class hierarchy |

So say you heavily use the `Geko_Wp_Post` function, and decide later to sub-class it to `Gloc_Post` because you want to add more functionality, then it won't be a problem. In a another scenario, say you're using a base class `Geko_Foo`. In the future, if `Geko_Wp_Foo` or `Geko_App_Foo` were to be implemented, no further changes to existing code will be necessary to instantiate the correct `*_Foo` class. You may choose to implement `Gloc_Foo` as well and this will resolve correctly.

## Method Overloading

Method overloading is always employed when appropriate to prevent the need of implementing concrete methods, especially if there is a very predictable pattern in how the various methods are named and used. This can save a lot of time in needlessly writing boilerplate code.

Take the following example:

```php
<?php

class FooBar extends Geko_Entity
{
	protected $_oRawEntity;

	...	
	public function getFirstName() {
		return $this->_oRawEntity->first_name;
	}
	
	public function getLastName() {
		return $this->_oRawEntity->last_name;
	}
	
	...	
	public function echoFirstName() {
		return $this->getFirstName();
	}
	
	public function echoLastName() {
		return $this->getLastName();
	}

	...
}

```

The boilerplate code above is avoided since `Geko_Entity` implements the `__call()` magic method that dynamically handles non-existent `get*()` and `echo*()` calls and produces the expected behavior.

> **Tip:** If the existing behavior of the overloaded methods is not quite what you want, you still have the option of implementing your own concrete methods. This simply overrides the default overloaded behavior with your own.

**Examples:**

| Overloaded Method | Class |
| --- | --- |
| `get*()` | `Geko_Entity` |
| `echo*()` | `Geko_Entity` |
| `new*()` | `Geko_Layout` |
| `once*()` | `Geko_Layout` |

## Related Classes

Certain Geko Framework classes naturally work and interact with each other. A prime example of this are the Entity/Query/Manage classes. These classes are typically defined as a group, such as `Gloc_Foo`, `Gloc_Foo_Query`, and `Gloc_Foo_Manage`. When the `Gloc_Foo_Manage` singleton is initialized, it is understood that it's defined table schema is directly related to the queries in `Gloc_Foo_Query`. In turn, it is also understood that iterating an instance of `Gloc_Foo_Query` will yield `Gloc_Foo` instances.

## Plugin Classes

Plugin classes are singleton classes that when defined, allows you to implemented hook methods to modify/manipulate existing data and/or functionality.
