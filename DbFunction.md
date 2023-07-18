`DbFunction` is a [DbRoutine](DbRoutine) descendant representing a [user defined function](https://en.wikipedia.org/w/index.php?title=User-defined_function&oldid=1155922654#Databases).

# Sample description file
```js
module.exports = {

  label: 'Some stored procedure',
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
  returns: 'TIMESTAMP',

  lang: 'SQL',

  body: `
    BEGIN
      /*TODO: implement some feature*/
    END;
  `,

/*
  options: [
    'VENDOR SPECIFIC 1',
    'VENDOR SPECIFIC 2',
  ],
*/
}
```