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

# Developing in the Geko Framework

Developing a Geko Theme using the Geko Framework differs in a number of ways from standard Wordpress theme development. It aims to solve a number of problems:

* how code is structured (especially when functionality becomes more complex).
