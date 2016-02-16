[Main](/jdesamero/Geko/wiki)

## Class Auto-loading

## Dynamic Class Resolution

## Method Overloading

## Placeholders

Placeholders in the Geko Framework are string fragments within a larger string and are replaced with an evaluated value where appropriates. Geko Framework placeholders will have two hashes (`#`) on both ends (e.g. `##Id##` or `##ThingType##`).

The only characters allowed are:

* lowercase and uppercase letters (`a-z A-Z`)
* dashes (`-`), and
* underscores (`_`)

**Examples:**

| Example Values | Context |
| --- | --- |
| `##pfx##` | Database or SQL builder related |
| `##Id##`, `##ThingType##`, `##foo_bar_baz##`, etc. | Entity related |
| `##geko_template_url##` | Constant evaluation |
