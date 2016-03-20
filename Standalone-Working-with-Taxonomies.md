[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Sample Taxonomy and Taxonomy Item Data

Let's manually populate the `{pfx}taxonomy` and `{pfx}taxonomy_item` database tables with some dummy values before proceeding with the next series of actions. For more information about the table schema, please see the (database schema documentation)[https://github.com/jdesamero/Geko/wiki/Standalone-Geko-Framework-Database-Schema#pfxtaxonomy-and-pfxtaxonomy_item-table].

**Sample `{pfx}taxonomy` Table Data:**

| `id` | `label` | `slug` | `rel_type_id` | `lang_id` | `is_system` |
| --- |  --- |  --- |  --- |  --- |  --- |
| `1` |  `Fruits` | `fruit` | `13` | `NULL` | `NULL` |
| `2` |  `Vegetables` | `vegetable` | `13` | `NULL` | `NULL` |

**Sample `{pfx}taxonomy_item` Table Data:**

| `id` | `taxonomy_id` | `label` | `slug` | `value` | `parent_id` |
| --- |  --- |  --- |  --- |  --- |  --- |
| `1` | `1` |  `Apple` | `apple` | `101` | `NULL` |
| `2` | `1` |  `Blood Orange` | `blood_orange` | `102` | `NULL` |
| `3` | `1` |  `Cherry` | `cherry` | `103` | `NULL` |
| `4` | `2` |  `Cabbage` | `cabbage` | `101` | `NULL` |
| `5` | `2` |  `Spinach` | `spinach` | `102` | `NULL` |
| `6` | `2` |  `Asparagus` | `asparagus` | `103` | `NULL` |
| `4` | `2` |  `Broccoli` | `broccoli` | `104` | `NULL` |

**Sample `{pfx}entity_type` Table Data:**

| `id` | `name` | `slug` | `description` |
| --- |  --- |  --- |  --- |
| ... | ... | ... | ... |
| `13` | `Thing` | `thing` | `NULL` |


<table><tr><td>
<b>Previous Topic:</b> [[6.3. Confirm Metadata is Being Saved|Standalone-Confirm-Metadata-is-Being-Saved]]
</td></tr></table>