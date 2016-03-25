[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity and Query Classes](Class-Reference-Entity-and-Query) → [Query Object Methods](Class-Reference-Query-Object-Methods)

## Theory of Operation

The `Geko_Entity_Query_Plugin` class...

## `setupEntityQuery()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oEntityQuery` | `Geko_Entity_Query` | | |
| `$aParams` | Array | Associative array | |

## `modifyQuery()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oQuery` | `Geko_Entity` | | |
| `$aParams` | `StdClass` | | |
| `$oEntityQuery` | `Geko_Entity` | | |

Return value is `$oQuery`.

## `setRawEntities()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aEntities` | Mixed | | |
| `$aParams` | String | | |
| `$aData` | String | | |
| `$oPrimaryTable` | `Geko_Entity` | | |
| `$oEntityQuery` | `Geko_Entity` | | |

## `addRawEntities()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aNewEntities` | Mixed | | |
| `$aAllEntities` | String | | |
| `$aParams` | `StdClass` | | |
| `$aData` | `Geko_Entity_Query` | | |
| `$oPrimaryTable` | Array | Associative array | |
| `$oEntityQuery` | Array | Associative array | |
