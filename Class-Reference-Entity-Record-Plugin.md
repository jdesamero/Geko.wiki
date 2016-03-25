[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference) → [Entity Record Plugin Class](Class-Reference-Entity-Record-Plugin)

## Theory of Operation

The `Geko_Entity_Record` class...

## `setupDelegate()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oDelegate` | `Geko_Delegate` | | |
| `$aParams` | Array | Associative array | |

## `constructEnd()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oRecordException` | `Geko_Entity_Record_Exception` | | |
| `$aErrors` | Array | Associative array | |
| `$aValues` | Array | Associative array | |
| `$sMode` | String |  | `insert` or `update` |
| `$oSubject` | `Geko_Entity` | | |
| `$oRecord` | `Geko_Entity_Record` | | |

Return value is `$oRecordException`.

## `throwValidate()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aValues` | Array | Associative array | |
| `$sMode` | String | | `insert` or `update` |
| `$oSubject` | `Geko_Entity` | | |
| `$oRecord` | `Geko_Entity_Record` | | |

## `handleOtherValues()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$aValues` | Array | Associative array | |
| `$sMode` | String | | `insert` or `update` |
| `$oSubject` | `Geko_Entity` | | |
| `$oRecord` | `Geko_Entity_Record` | | |

## `beforeDelete()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oSubject` | `Geko_Entity` | | |
| `$oRecord` | `Geko_Entity_Record` | | |

## `afterDelete()` Method

| Argument | Type | Description | Example Values |
| --- | --- | --- | --- |
| `$oSubject` | `Geko_Entity` | | |
| `$oRecord` | `Geko_Entity_Record` | | |
