[Main](/jdesamero/Geko/wiki)

## Class Auto-loading

## Dynamic Class Resolution

Dynamic class resolution allows for great flexibility in utilizing existing classes in the Geko Framework, while also allowing for them to be sub-classed if desired. Using hard-coded class names will paint you into a corner, and can be problematic if you decide to change your mind later on.

The general idea behind this is as follows, say you want to instantiate a class called `Thing`. Dynamic class resolution will see if the class exists, and if not, is then prefixed until a matching class is found. First, it starts with Gloc_, and then Geko_Wp_ for a Wordpress deployment, and Geko_App_ for a standalone deployment, and finally Geko_.

The order of resolution for `Thing` would be something like:

`Thing` → `Gloc_Thing` → `Geko_Wp_Thing` or `Geko_App_Thing` → `Geko_Thing` → Finally, give up silently if no match is found

The key here is the order of the prefixing used.

## Method Overloading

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
