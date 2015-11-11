Previously, each new page created while using the Geko Core Plugin declared a class like so: `class Gloc_Layout_Template extends Gloc_Layout { }`. This convention generally worked because each declaration of this class was occurring on a different page. 

However, if you wanted to compile more than one template in one file, you would run into problems, as obviously you cannot declare more than once class of the same name in the same file.

To circumvent this problem, template class names have been updated to follow a new convention. Now each template file declares a unique class, reflective of the filename. 

For example:

`page.php` will use 
```php
<?php

class Gloc_Layout_Page extends Gloc_Layout {
	...
}
```

`page_login.php` will use
```php
<?php

class Gloc_Layout_PageLogin extends Gloc_Layout {
	...
}
```

As seen in the examples above, the class grabs the last component of its name from the filename. Depending on the filename, it will follow a certain convention:

One-word names simply turn to uppercase, as in the `page.php` example. 

Filenames which are two or more words become camel-cased, as in the `page_login.php` example (it should be noted that any filenames containing more than one word should use an underscore(_) to separate the words and not a hyphen(-) or camel-casing). 

`layout_main.php` is a special case and maintains a format of `class Gloc_Layout_Main extends Gloc_Layout { }` (with ‘layout’ and ‘main’ separated with an underscore in the class name, as opposed to becoming camel-cased).

The template files that are created when you deploy a site using the Geko Core Plugin will contain this convention by default, but you should be aware of it as you add and alter template files in order to maintain a consistent convention.
