`DbModel` is an object representing the logical structure of a database.

# Constructor

The only parameter, the bag of options, is mostly passed to [DbObjectMap](DbObjectMap), except for `db` option stored as eponymous property.

```js
const myDB = // initialize connection
const myModel = new DbModel ({
  db: myDB,
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
  },
// ext: '.js',
// merger: new myDbObjectMerger (someMergingOptions)
})
```

If `db` is set, the model injects there a reference to itself: `myModel.db.model === myModel`.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `map` | [DbObjectMap](DbObjectMap) | Collection of [DbRelation](DbRelation)s of the database described
| `db` | [DbPool](DbPool) | Source of physical connections to the database
| `lang` | [DbLang](DbLang) | Normally, a copy of `db.lang` made by `loadModules ()`

# Events
| Name | AKA | Description |
| ---- | ----| ----------  |
`'modules-loaded'` | `DbModel.EV_MODULES_LOADED` | Emitted by [`loadModules ()`](#loadModules) after [`this.map`](DbObjectMap) is completely loaded with values [merged](DbObjectMerger). By default, the [`createObjects ()`](#createObjects) invoker is subscribed here.
`'object-created'` | `DbModel.EV_OBJECT_CREATED` | Emitted for each object created during [`createObjects ()`](#createObjects).  [`DbObject.setLang ()`](https://github.com/do-/node-doix-db/wiki/DbObject#setlang) is subscribed here.
`'objects-created'` | `DbModel.EV_OBJECTS_CREATED` | Emitted at end of [`createObjects ()`](#createObjects). By default, the [`resolveReferences ()`](#resolveReferences) invoker is subscribed here.


# Methods
## allInstancesOf
For a given [DbObject](DbObject) descendant class, this generator lists all objects contained in the `.map` being instances of this class.

## loadModules
This synchronous method loads the database object definitions given as module files. Basically calls `map.load ()`. At the end, emits the `'modules-loaded'` event.

At this stage, `this.map` is filled up with database object definitions presented as plain objects.

By default, emitting `'modules-loaded'` leads to invoking [`createObjects ()`](#createObjects).

## createObject
This synchronous method takes a string `name` and the arbitrary object `pojo`, sets `name` therein, calls `lang.getDbObjectClass ()` for the `pojo` and returns the new instance of that class having passed the same argument to the constructor.

## createObjects
This synchronous method scans `this.map`, invokes `createObject` for each `[name, pojo]` entry and replaces the value with the obtained result.

So, for example, `{columns, pk}` objects become [DbTable](DbTable) instances, with [DbColumn](DbColumn) definitions [parsed](DbColumn#parse-) from DSL sources.

For each object created, the `name` proprty is injected, same as the key in the `map`.

At the end, emits the `'objects-created'` event.

## resolveReferences
This synchronous method scans `this.map` for [DbRelation](DbRelation) instances and completes initialization of [DbReference](DbReference)s of their `columns` by setting `targetRelation` / `targetColumnName` / `targetColumn` and copying `targetColumn.type` to the cost column type.

## createQuery
This synchronous method takes no parameters and returns a new instance of [DbQuery](DbQuery) for the underlying database.