[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity and Query Classes](Class-Reference-Entity-and-Query) → [Entity Object Methods](Class-Reference-Entity-Object-Methods)

## Theory of Operation

The `Geko_Entity_Plugin` class...

## `setupEntity()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oEntity` | `Geko_Entity` | | |
| `$aParams` | Array | Associative array | |

## `constructEnd()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oEntity` | `Geko_Entity` | | |
| `$oRawEntity` | `StdClass` | | |
| `$oQuery` | `Geko_Entity` | | |
| `$aData` | Array | Associative array | |
| `$aQueryParams` | Array | Associative array | |
| `$oPrimaryTable` | `Geko_Sql_Table` | | |

## `getEntityPropertyValue()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$mValue` | Mixed | | |
| `$sProperty` | String | | |
| `$sIndex` | String | | |
| `$oEntity` | `Geko_Entity` | | |

Return value is `$mValue`.

## `getRawMeta()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$mValue` | Mixed | | |
| `$sMetaKey` | String | | |
| `$oRawEntity` | `StdClass` | | |
| `$oQuery` | `Geko_Entity_Query` | | |
| `$aData` | Array | Associative array | |
| `$aQueryParams` | Array | Associative array | |
| `$oPrimaryTable` | `Geko_Sql_Table` | | |
| `$oEntity` | `Geko_Entity` | | |

Return value is `$mValue`.