`DbTable` is a [DbRelation](DbRelation) descendant describing a regular relational database table.

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this table belongs to.
| `name`| `String` | logical name of this table in the containing [DbSchemaSource](DbSchemaSource). May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName`| `String` | fully qualified and quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key
| `data` | [`Object`] | the list of records that must be present in that table
| `keys`| {String: [DbIndex](DbIndex)} Object| index definitions
| `triggers` | [[DbTrigger](DbTrigger)] | the list of table's triggers

# Sample description file
```js
module.exports = {

    label: 'Some table',

    columns: {
        id:       'int  // PK',
        name:     'text // Technical name',
        label:    'text // Human readable name',
        priority: 'int  // Bigger values first',
    },
    
    pk: 'id',

    data: [             // mandatory data for system dictionaries
        {id: 1, name: 'admin'},
        {id: 2, name: 'user'},
    ],

    keys: {
        bad_idea :   null,                     // this index will be removed, if not yet
        label    :  'label',                   // like {parts: ['label']},
        priority : ['priority DESC', 'label'], // like {parts: ['priority DESC', 'label']},
        a_very_custom_index : {
//        localName :  ['ix_some_table_cust'],
          parts     :  ['SUBSTR(name, 1, 10) DESC NULLS FIRST'],
          options   :  [
            'UNIQUE',
            'USING BTREE',
            'WHERE priority = 10',
          ],
        },
    },

    triggers: [

    	{
//		options: 'CONSTRAINT',
		phase  : 'BEFORE INSERT OR UPDATE',
		action : 'FOR EACH ROW',
		sql    : `
			/* trigger body */
		`,
    	},

    ],

}
```