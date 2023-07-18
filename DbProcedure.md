`DbProcedure` is a [DbRoutine](DbRoutine) descendant representing a [stored procedure](https://en.wikipedia.org/wiki/Stored_procedure).

Its interface is totally inherited from [DbRoutine](DbRoutine), without any addition.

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

  lang: 'LMNOPQRST',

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