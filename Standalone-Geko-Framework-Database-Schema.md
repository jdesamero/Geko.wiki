[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## `{pfx}entity_type` Table

The `{pfx}entity_type` table is instantiated in the class `Geko_App_Entity_Type_Manage`. The records in the table correspond to other database tables used by `Geko_Entity` classes.

**`{pfx}entity_type` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Smallint | Primary key |
| `name` | Longtext | Human-readable name for entity |
| `slug` | Varchar (255) | Unique text identifier for entity. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `description` | Longtext | Description of entity |

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_entity_type_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_entity_type_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}entity_type` Table Example__ |

The entity type ids are then referenced by a number of other tables.

## `{pfx}meta_key` Table

The `{pfx}meta_key` table instantiated in the class `Geko_App_Meta_Key_Manage`. This table is used to store metadata keys so that metadata tables can reference the numeric ids, instead of string keys which can be inefficient. The `rel_type_id` field indicates to which table the meta key belongs to. The `lang_id` field specifies the language of the meta key, which can allow for the Geko Framework to implement database level language translations.

Another field, `is_multiple` indicates if a meta-data field can have multiple items, or otherwise would be a singular value.

> **Tip:** The combination of `slug`, `rel_type_id`, and `lang_id` should be unique for each meta key entry.

**`{pfx}meta_key` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Int | Primary key |
| `label` | Longtext | Human-readable name for meta key |
| `slug` | Varchar (255) | Text identifier for meta key. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `rel_type_id` | Smallint | Corresponds to a `{pfx}entity_type` id |
| `lang_id` | Smallint | Corresponds to a `{pfx}language` id |
| `is_multiple` | Tinyint | Boolean flag that indicates if the meta-data can have multiple instances |

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_meta_key_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_meta_key_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}meta_key` Table Example__ |

## Meta-data Tables

Meta-data tables essentially follows the same structure. Say you have a hypothetical entity table `{pfx}thing`, it's corresponding meta-data table would be `{pfx}thing_meta`.

**(Hypothetical) `{pfx}thing_meta` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Bigint | Primary key |
| `thing_id` | Bigint | This is a foreign key to the primary key field of the hypothetical `{pfx}thing` table. |
| `meta_key_id` | Int | |
| `value` | Longtext | |
| `sub_key` | Longtext | |
| `sub_key_order` | Int | |

> **Important:** The `thing_id` field in the above example is contextual to the `{pfx}thing` table and will be different for other tables. So, for something like the `{pfx}taxonomy` table, this field would be `{pfx}taxonomy_id`.

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_metadata_handling_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_metadata_handling_diagram.png" width="277" /></a> |
| :---: |
| __Meta-data Table Example__ |

## `{pfx}taxonomy` and `{pfx}taxonomy_item` Table

The `{pfx}taxonomy` and `{pfx}taxonomy_item` tables are referenced in the `Geko_App_Taxonomy_Manage` and `Geko_App_Taxonomy_Item_Manage` classes respectively. This allows for enumerations, categories, tags, and other various taxonomic structures to be assigned to an entity.

The `{pfx}taxonomy` table defines a taxonomy. As with the `{pfx}meta_key` table, you can assign it to an entity type, via the `rel_type_id`, and a language, via the `lang_id` field.

> **Tip:** The combination of `slug` and `rel_type_id` should be unique for each taxonomy.

**`{pfx}taxonomy` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Int | Primary key |
| `label` | Longtext | Human-readable label for entity |
| `slug` | Varchar (255) | Text identifier for taxonomy. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `rel_type_id` | Smallint | Corresponds to a `{pfx}entity_type` id |
| `is_system` | Tinyint | Boolean flag that indicates if taxonomy is system level, which means it's used by the Geko Framework and should not be modified |

The `{pfx}taxonomy_item` table defines the items belonging to a taxonomy. The `slug` should be unique for a particular taxonomic grouping (items that have the same `taxonomy_id`), as should the `value`. Items can be organized in a hierarchical structure via the `parent_id` field.

**`{pfx}taxonomy_item` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Bigint | Primary key |
| `taxonomy_id` | Int | Corresponds to a `{pfx}taxonomy` id |
| `label` | Longtext | Human-readable name for taxonomy item |
| `slug` | Varchar (255) | Text identifier for taxonomy item. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `value` | Longtext | An arbitrary value that corresponds to the taxonomy item. |
| `parent_id` | Bigint | Corresponds to another `{pfx}taxonomy_item` id, indicating a hierarchical relationship |

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_taxonomy_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_taxonomy_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}taxonomy` and `{pfx}taxonomy_item` Table Example__ |

## `{pfx}language` Table

The `{pfx}language` table instantiated in the class `Geko_App_Langauge_Manage`. The records in this table correspond to languages used in a deployment, allowing for multi-lingual support to an application.

**`{pfx}language` Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Smallint | Primary key |
| `name` | Longtext | Human-readable name for the language |
| `slug` | Varchar (255) | Text identifier for taxonomy. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `is_default` | Tinyint | Boolean flag that indicates if the language is the default language. Only one language should have this flag set. |

The records in the `{pfx}language` correspond to the `lang_id` field of the `{pfx}meta_key` table, and may be utilized by other tables.

> **Tip:** If the `lang_id` is left as empty, it would typically mean that the record would use the default language (indicated by the `is_default` field).

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_languages_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_languages_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}language` Table Example__ |

## `{pfx}entity_role` Table

The `{pfx}entity_role` table instantiated in the class `Geko_App_Entity_Role_Manage`. This table allows you to define roles for certain entity types (such as contacts, companies, etc.) which can then serve as a basis for custom views, permissions, and other functionality. Only certain entities, we can call them "roled entities" would have the appropriate roles defined in this table.

**Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Smallint | Primary key |
| `name` | Longtext | Human-readable name for the role |
| `slug` | Varchar (255) | Unique text identifier for role. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `rel_type_id` | Smallint | Corresponds to a `{pfx}entity_type` id |

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_role_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_role_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}entity_role` Table Example__ |

## `{pfx}entity_rel` Table

The `{pfx}entity_rel` table is instantiated in the class `Geko_App_Entity_Rel_Manage`. The purpose of this table is to create relationships between entities (such as: units, properties, etc.) and "roled entities" (such as: contacts, companies, etc.), and indicate the roled entity's role. As such, since this is a purely relational table, it does not have a primary key.

**Fields:**

| Field Name | Type | Description |
| --- | --- | --- |
| `entity_rel_id` | Bigint | Corresponds to a unique id to any of the records in the tables registered in `{pfx}entity_type` |
| `entity_rel_type_id` | Smallint | Corresponds to a `{pfx}entity_type` id |
| `subject_rel_id` | Bigint | Corresponds to a unique id to any of the records that are "roled entities" |
| `subject_role_id` | Smallint | Corresponds to a `{pfx}entity_role` id |

For an illustration of how this works, see the diagram below:

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_entity_rel_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_entity_rel_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}entity_rel` Table Example__ |