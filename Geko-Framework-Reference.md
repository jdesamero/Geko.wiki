[Main](/jdesamero/Geko/wiki)

## Class Auto-loading

## Dynamic Class Resolution

## Method Overloading

## Placeholders

Placeholders in the Geko Framework are string fragments within a larger string and are replaced with an evaluated value where appropriate. Geko Framework placeholders will have two hashes (`#`) on both ends (e.g. `##Id##` or `##ThingType##`).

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
