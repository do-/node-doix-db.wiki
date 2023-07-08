`DbTrigger` is an [DbObject](DbObject) descendant describing a [DbTable](DbTable)'s trigger.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `table`| [DbTable](DbTable) | The table this trigger belongs to
| `name`| `String` | logical name of this trigger. Normally, generated.
| `options`| `String` | The DDL text to place between `CREATE` and `TRIGGER` 
| `phase`| `String` | The DDL text to place before `ON` 
| `action`| `String` | The DDL text to place between `ON` and the trigger body
| `sql`| `String` | The trigger prodedure body source code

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