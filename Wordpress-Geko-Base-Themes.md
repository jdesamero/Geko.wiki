[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

# Introduction

Developing a **Geko Theme** using the **Geko Framework** differs in a number of ways from standard Wordpress theme development. It utilizes an object-oriented approach to development (rather than procedural) for better organization and structure of code, especially for more complex projects. It also employs OOP design patterns (*Singleton*, *Factory*, *Decorator*, *Composite*, etc.) which promotes better extensibility and code re-use.

A **Geko Theme** relies on the [Geko Core Plugin](Wordpress-Geko-Core-Plugin). The **Geko Core Plugin** has a number of base classes and libraries required to get a Geko Theme started.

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

* [Geko Bare Minimum](Wordpress-Geko-Base-Themes#geko-bare-minimum)
* [Geko Base](Wordpress-Geko-Base-Themes#geko-base)
* [Geko Base with Login](Wordpress-Geko-Base-Themes#geko-base-with-login)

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

The **Geko Base** theme comes with basic styling and layout, as well as a few sample pages to get started.  

Some items that can be built upon include:
* Image/Content slider
* Search bar
* Aggregation post (News)
* Form (Contact Us, uses Gravity Forms)
* Multiple navigation layers (side nav)
* Examples of pulling in meta data, and child pages/post categories

Files in the **Geko Base** theme:

```
themes\
	geko_base\
		etc\
			config.xml
			register.xml
		images\
		includes\
			library\
				Gloc\
					Layout\
						Shared\
							Entity.php
							Widgets.php
						Renderer.php
					Page\
						Meta.php
						Query.php
					Post\
						Meta.php
						Query.php
					Service\
						Form.php
						Process.php
					User\
						Manage.php
						Meta.php
						Query.php
					Layout.php
					Page.php
					Post.php
					User.php
			empty.inc.php
			functions.inc.php
		styles\
			gallery.css
			gloc_page_meta.css
			gloc_post_meta.css
			pagination.css
		404.php
		archive.php
		archives.php
		author.php
		category.php
		functions.php
		homepage.php
		layout_main.php
		layout_widgets.php
		links.php
		nosidebar.php
		notification.php
		page.php
		page_ajax.php
		page_form.php
		page_news.php
		search.php
		single.php
		single-news.php
		sitemap.php
		style.css
		tag.php
		utility.php
```

# Geko Base with Login

Like the **Geko Base** theme, the **Geko Base with Login** theme comes with basic styling and layout, as well as a few sample pages to get started.  As it's name suggests, it also includes sign-in/registration functionality.

In addition to the features included in **Geko Base**, **Geko Base with Login** includes the ability to allow:
* User registration
* Account activation
* User profile updating
* User login
* Password reset
* User unsubscribe

You would use this theme when:
* You are building a theme that requires user accounts and authentication

Files in the **Geko Base with Login** theme:

```
themes\
	geko_base\
		etc\
			config.xml
			register.xml
		images\
		includes\
			library\
				Gloc\
					Layout\
						Shared\
							Entity.php
							Widgets.php
						Renderer.php
					Page\
						Meta.php
						Query.php
					Post\
						Meta.php
						Query.php
					Service\
						Form.php
						Process.php
						Profile.php
					User\
						Manage.php
						Meta.php
						Query.php
					Layout.php
					Page.php
					Post.php
					User.php
			empty.inc.php
			functions.inc.php
		js\
			Gloc\
				Login.js
				Status.js
			Gloc.js
		styles\
			gallery.css
			gloc_page_meta.css
			gloc_post_meta.css
			pagination.css
		404.php
		activate.php
		archive.php
		archives.php
		author.php
		category.php
		functions.php
		homepage.php
		layout_main.php
		layout_widgets.php
		links.php
		nosidebar.php
		notification.php
		page.php
		page_ajax.php
		page_form.php
		page_login.php
		page_login_activate_account.php
		page_login_forgot_password.php
		page_login_register.php
		page_login_set_password.php
		page_login_unsubscribe.php
		page_login_update_profile.php
		page_news.php
		search.php
		single.php
		single-news.php
		sitemap.php
		style.css
		tag.php
		utility.php
```
