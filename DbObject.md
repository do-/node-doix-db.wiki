`DbObject` is a class describing an element of database schema, such as [DbRelation](DbRelation) ([DbTable](DbTable), [DbView](DbView) etc.) or another entity like stored procedure and so on.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name`| `String` | name of this object in the database and in the containing [DbObjectMap](DbObjectMap)

# Constructor
This class is considered abstract, so the constructor
```js
new DbObject ({name})
```
should never be called explicitly.

In the base implementation, it just:
* checks `name` for being a non empty string and
* copies all properties from the given argument to `this`.