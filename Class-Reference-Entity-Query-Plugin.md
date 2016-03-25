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
| `$oQuery` | `Geko_Entity_Query` | | |
| `$aParams` | `StdClass` | | |
| `$oEntityQuery` | `Geko_Entity_Query` | | |

Return value is `$oQuery`.

## `setRawEntities()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aEntities` | Array | Basic array | |
| `$aParams` | Array | Associative array | |
| `$aData` | Array | Associative array | |
| `$oPrimaryTable` | `Geko_Sql_Table` | | |
| `$oEntityQuery` | `Geko_Entity_Query` | | |

## `addRawEntities()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aNewEntities` | Array | Basic array | |
| `$aAllEntities` | Array | Basic array | |
| `$aParams` | Array | Associative array | |
| `$aData` | Array | Associative array | |
| `$oPrimaryTable` | `Geko_Sql_Table` | | |
| `$oEntityQuery` | `Geko_Entity_Query` | | |
