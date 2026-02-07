`DbCsvPrinter` is a [Transform](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamtransform) converting:
* an input readable stream of objects representing records
* into the corresponding binary (utf-8 encoded) [CSV](https://datatracker.ietf.org/doc/html/rfc4180) stream.

It's designed mainly to bulk write data into databases, but may be used for export into files etc.

```js
const toCSV = new DbCsvPrinter ({
   table             : db.model.find ('users'),
   columns           : ['uuid', 'label'],
// columns           : {uuid: 'UUID!', label: 'VARCHAR (255)'}, // ad hoc definition
// lang              : db.lang,                                 // needed unless `table` is set
// NULL              : '\\N',                                   // default in ClickHouse
// NaN               : 'nan',                                   // canonical in ClickHouse
// TRUE              : 'Y',                                     // Oracle traditional
// FALSE             : 'N',                                     // ibid.
// POSITIVE_INFINITY :  'Infinity',                             // canonical in PostgreSQL
// NEGATIVE_INFINITY : '-Infinity',                             // ibid.
})

myReadableObjectStream.pipe (toCSV).pipe (myWritableBinaryStream)
```
# Options
## General
|Name|Type|Description
|-|-|-|
|`table`|[DbRelation](DbRelation)|The dataset description. May be omitted
|`columns`|[String] or {String: String} or {String: [DbColumn](DbColumn)}|List of `table`'s column names or a name keyed object of [DbColumn](DbColumn) definitions
|`lang`|[DbLang](DbLang)|Needed to construct the [DbColumn](DbColumn) array if `table` is not provided

## Special literals
|Name|Mapped value(s)|Default|Possible alternative|Notes
|-|-|-|-|-|
|`FALSE`|`false`|`'0'`|`'N'`
|`NaN`|`Number.NaN`|`'NaN'`|`'nan'`| [DbTypeArithmeticFloat](https://github.com/do-/node-doix-db/wiki/DbTypeArithmeticFloat) only
|`NEGATIVE_INFINITY`|`-Infinity`|`'-inf'`|`'-Infinity'`| [DbTypeArithmeticFloat](https://github.com/do-/node-doix-db/wiki/DbTypeArithmeticFloat) only
|`NULL`|`null`, `undefined`|`''`|`'\\N'`
|`POSITIVE_INFINITY`|`Infinity`|`'inf'`|`'Infinity'`| [DbTypeArithmeticFloat](https://github.com/do-/node-doix-db/wiki/DbTypeArithmeticFloat) only
|`TRUE`|`true`|`'1'`|`'Y'`

# Encoding rules
Each record is printed as a text line terminated with `'\n'`.

Fields are separated by `','`.

For [DbTypeCharacter](DbTypeCharacter) columns, the content is enclosed in double quotes (`"`), internal double quotes are doubled.

For [DbTypeArithmeticFixed](DbTypeArithmeticFixed) columns, the values are formatted with [toFixed ()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed).

For [DbTypeDate](DbTypeDate) columns, [Date](Date)s are formatted as `YYYY-MM-DD` (ISO), string values are truncated to 10 characters.

For [DbTypeTimestamp](DbTypeTimestamp) columns, [Date](Date)s are formatted as `YYYY-MM-DD hh:mm:ss.iii` (ISO). Without the `scale` set for the column to a positive number, the value is truncated to 19 characters. With a positive `scale`, up do `1 + scale` more characters are printed (`.` + the fractional part).