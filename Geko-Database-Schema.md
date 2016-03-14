## `{pfx}entity_type` Table

The `{pfx}entity_type` table is instantiated in the class `Geko_App_Entity_Type_Manage`. The records in the table correspond to other database tables used by `Geko_Entity` classes. See the diagram below for an illustration of this.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_entity_type_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_entity_type_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}entity_type` Table Example__ |

The entity type ids are then referenced by a number of other tables.

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Smallint | Primary key |
| `name` | Longtext | Human-readable name for entity |
| `slug` | Varchar (255) | Unique text identifier for entity. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `description` | Longtext | Description of entity |

## `{pfx}entity_rel` Table

The `{pfx}entity_rel` table is instantiated in the class `Geko_App_Entity_Rel_Manage`.

(Content to come...)

## `{pfx}meta_key` Table

The `{pfx}meta_key` table instantiated in the class `Geko_App_Meta_Key_Manage`.

| <a href="http://dev.geekoracle.com/wiki_images/Geko/table_meta_key_diagram.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/table_meta_key_diagram.png" width="277" /></a> |
| :---: |
| __`{pfx}meta_key` Table Example__ |

| Field Name | Type | Description |
| --- | --- | --- |
| `id` | Int | Primary key |
| `label` | Longtext | Human-readable name for meta key |
| `slug` | Varchar (255) | Unique text identifier for meta key. Must only contain lowercase letters (`a-z`), possibly numbers (`0-9`), or underscores (`_`). |
| `rel_type_id` | Smallint | Corresponds to a `{pfx}entity_type` id |
| `lang_id` | Smallint | Corresponds to a `{pfx}language` id |
| `is_multiple` | Tintint | Boolean flag that indicates if the meta-data can have multiple instances |


## `{pfx}taxonomy` and `{pfx}taxonomy_item` Table

The `{pfx}taxonomy` and `{pfx}taxonomy_item` tables are referenced in the `Geko_App_Taxonomy_Manage` and `Geko_App_Taxonomy_Item_Manage` classes respectively.

## `{pfx}language` Table
