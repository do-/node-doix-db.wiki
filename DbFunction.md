`DbFunction` is a [DbRoutine](DbRoutine) descendant representing a [user defined function](https://en.wikipedia.org/w/index.php?title=User-defined_function&oldid=1155922654#Databases).

As for all [DbObject](DbObject)'s descendants, instances of this class should only be created by calling `DbSchema`'s [create](DbSchema#create) method (normally, in the course of [add](DbSchema#add)ing).

# Properties
See [DbObject's Properties](DbObject#Properties)

See [DbRoutine's Properties](DbRoutine#Properties)

| Name | Type | Description 
| ------| -- |-- |
|`returns`| String | The return data type name|

# Sample description
```js
// module.exports = 
{

  comment: 'My own function',
/*
  parameters: [
    'id INT',
    'delta DECIMAL (10,2) = 0',
    'OUT accrued DECIMAL (10,2)',
    {
      name: 'xtra',
      mode: 'INOUT',
      type: 'TEXT',
      default: "''",
    },
  ],
*/
  returns: 'BOOLEAN',

  lang: 'SQL',

  body: `NOW () IS NULL`,

/*
  options: [
    'VENDOR SPECIFIC 1',
    'VENDOR SPECIFIC 2',
  ],
*/
}
```