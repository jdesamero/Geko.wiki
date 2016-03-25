[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity Record Plugin Class](Class-Reference-Entity-Record-Plugin)

## Theory of Operation

The `Geko_Entity_Record` class...

## `setupDelegate()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oDelegate` | `Geko_Entity` | | |
| `$aParams` | Array | Associative array | |

## `constructEnd()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oRecordException` | `Geko_Entity` | | |
| `$aErrors` | `StdClass` | | |
| `$aValues` | `Geko_Entity` | | |
| `$sMode` | Array | Associative array | |
| `$oSubject` | Array | Associative array | |
| `$oRecord` | `Geko_Sql_Table` | | |

Return value is `$oRecordException`.

## `throwValidate()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aValues` | Mixed | | |
| `$sMode` | String | | |
| `$oSubject` | String | | |
| `$oRecord` | `Geko_Entity` | | |

## `handleOtherValues()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aValues` | Mixed | | |
| `$sMode` | String | | |
| `$oSubject` | `StdClass` | | |
| `$oRecord` | `Geko_Entity_Query` | | |

## `beforeDelete()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oSubject` | Mixed | | |
| `$oRecord` | String | | |

## `afterDelete()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oSubject` | Mixed | | |
| `$oRecord` | String | | |
