`DbTrigger` is an [DbObject](DbObject) descendant describing a [DbTable](DbTable)'s trigger.

# Properties
| Name | Type | Value | Description
| ------| -- |-- |-- |
| `table`| [DbTable](DbTable) | Set automatically | The table this trigger belongs to
| `name`| `String` | Normally, generated, but may be set explicitly | logical name of this trigger. 
| `options`| `String` | `''` by default| The DDL text to place between `CREATE` and `TRIGGER` 
| `phase`| `String` | MUST be set | The DDL text to place before `ON` 
| `action`| `String` | `''` (**not** `FOR EACH ROW`) by default  | The DDL text to place between `ON` and the trigger body
| `sql`| `String` | MUST be set | The trigger prodedure body source code

# Sample fragment of a [DbTable](DbTable) description file
```js
    {
/* CREATE */
//	options: '',
/* TRIGGER ${qName} */
	phase  : 'BEFORE INSERT OR UPDATE',
/* ON ${table.qName} */
	action : 'FOR EACH ROW /* WHEN TRUE */',
	sql    : `
		/* trigger body */
	`,
    },
```