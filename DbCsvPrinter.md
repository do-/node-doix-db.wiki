`DbCsvPrinter` is a [Transform](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamtransform) converting:
* an input readable stream of objects representing records
* into the corresponding binary (utf-8 encoded) [CSV](https://datatracker.ietf.org/doc/html/rfc4180) stream.

It's designed mainly to bulk write data into databases, but may be used for export into files etc.

```js
const toCSV = new DbCsvPrinter ({
   table: db.model.find ('users'),
   columns: ['uuid', 'label'],
// columns: {uuid: 'UUID!', label: 'VARCHAR (255)'}, // ad hoc definition
// lang: db.lang, // needed unless `table` is set
// NULL: '\\N',
})

myReadableObjectStream.pipe (toCSV).pipe (myWritableBinaryStream)
```
# Options
|Name|Type|Description
|-|-|-|
|table|[DbRelation](DbRelation)|THe dataset description. May be omitted
