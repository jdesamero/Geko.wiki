# Introduction

Developing a **Geko Theme** using the **Geko Framework** differs in a number of ways from standard Wordpress theme development. It utilizes an object-oriented approach to development (rather than procedural) for better organization and structure of code, especially for more complex projects. It also employs OOP design patterns (*Singleton*, *Factory*, *Decorator*, *Composite*, etc.) which promotes better extensibility and code re-use.

A **Geko Theme** relies on the [[Geko Core Plugin]]. The **Geko Core Plugin** has a number of base classes and libraries required to get a Geko Theme started.

## How It Works

First, the `functions.php` file in the theme ensures that the **Geko Core Plugin** is active and loaded. (This file contains boilerplate code that shouldn't be modified.) A number of classes, prefixed with `Geko_Wp_` (and `Geko_`) can now be utilized and extended.

As a convention, classes within a **Geko Theme** that extend `Geko_Wp_` classes should use the `Gloc_` prefix (which stands for *G*eko *loc*al).

For example, in `includes/functions.inc.php`:

```php
<?php

// do customizations normally done in functions.php here
class Gloc_Bootstrap extends Geko_Wp_Bootstrap
{
	
}

...
```
And in `includes/library/Gloc/Layout.php`

```php
<?php

// layout classes can extend Gloc_Layout instead of Geko_Wp_Layout directly,
// allowing for theme specific customizations
class Gloc_Layout extends Geko_Wp_Layout
{
	...
}

```

## Geko Base Themes

When developing using Geko, there are 3 base themes to choose from:

* [[Geko Bare Minimum|Geko Base Themes#geko-bare-minimum]]
* [[Geko Base|Geko Base Themes#geko-base]]
* [[Geko Base with Login|Geko Base Themes#geko-base-with-login]]

# Geko Bare Minimum

As the name suggests, the **Geko Bare Minimum** theme contains the bare minimum files to get a Geko theme started.

Things to note about this theme:

* Completely empty `style.css`
* Has two Wordpress template files, `index.php` and `single.php`
* Minimum boilerplate code to get the theme going `functions.php`, `layout_main.php`, `layout_widgets.php`, etc.

You would use this theme when:

* Developing a specialty theme from scratch
* Learn how to develop using the Geko framework

Files in the **Geko Bare Minimum** theme:

```
themes\
	geko_bare_minimum\
		etc\
			register.xml
		functions.php
		includes\
			empty.inc.php
			functions.inc.php
			library\
				Gloc\
					Layout\
						Renderer.php
						Shared\
							Entity.php
							Widgets.php
					Layout.php
		index.php
		layout_main.php
		layout_widgets.php
		single.php
		style.css
```

# Geko Base

Content to come...

# Geko Base with Login

Content to come...
