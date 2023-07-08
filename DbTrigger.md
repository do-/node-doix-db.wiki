`DbTrigger` is an object describing a [DbTable](DbTable)'s trigger.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name`| `String` | logical name of this trigger. Normally, generated.
| `qName`| `String` | quoted name of the trigger safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `options`| `String` | The DDL text to place between `CREATE` and `TRIGGER` 
| `phase`| `String` | The DDL text to place before `ON` 
| `action`| `String` | The DDL text to place between `ON` and the trigger body
| `sql`| `String` | The trigger prodedure body source code

# Sample fragment of a [DbTable](DbTable) description file
```js

    	{

	/* CREATE */
//		options: 'CONSTRAINT',
	/* TRIGGER ${qName} */
		phase  : 'BEFORE INSERT OR UPDATE',
	/* ON ${table.qName} */
		action : 'FOR EACH ROW',
		sql    : `
			/* trigger body */
		`,
    	},


}
```