`DbModel` is an object representing the logical structure of a database.

# Constructor

The only parameter, the bag of options, is mostly passed to [DbObjectMap](DbObjectMap), except for `db` and `detector` options stored as eponymous properties.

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
// detector: new myDbObjectTypeDetector (someTypeDetectingOptions)
})
```

If `db` is set, the model injects there a reference to itself: `myModel.db.model === myModel`.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `map` | [DbObjectMap](DbObjectMap) | Collection of [DbRelation](DbRelation)s of the database described
| `detector` | [DbObjectTypeDetector](DbObjectTypeDetector) | Provider of the `getClass ()` method used to guess the DB object type (like [DbTable](DbTable) or [DbView](DbView)) by the corresponding POJO definition.
| `db` | [DbPool](DbPool) | Source of physical connections to the database

# Events
| Name | AKA | Description |
| ---- | ----| ----------  |
`'modules-loaded'` | `DbModel.EV_MODULES_LOADED` | Emitted by [`loadModules ()`](#loadModules) after [`this.map`](DbObjectMap) is completely loaded with values [merged](DbObjectMerger). By default, the [`createObjects ()`](#createObjects) invoker is subscribed here.
`'object-created'` | `DbModel.EV_OBJECT_CREATED` | Emitted for each object created during [`createObjects ()`](#createObjects). If `db` is set for the model, [`db.lang.adjustdbobject ()`](DbLang#adjustdbobject) is subscribed here.
`'objects-created'` | `DbModel.EV_OBJECTS_CREATED` | Emitted at end of [`createObjects ()`](#createObjects).

# Methods
## loadModules
This synchronous method loads the database object definitions given as module files. Basically calls `map.load ()`. At the end, emits the `'modules-loaded'` event.

At this stage, `this.map` is filled up with database object definitions presented as plain objects.

By default, emitting `'modules-loaded'` leads to invoking [`createObjects ()`](#createObjects).

## createObjects
This synchronous method scans `this.map`, invokes `detector.getClass ()` for each value found and replaces it with the new instance of the class obtained for which the former value (plain object) is passed as an argument to the constructor.

So, for example, `{columns, pk}` objects become [DbTable](DbTable) instances, with [DbColumn](DbColumn) definitions [parsed](DbColumn#parse-) from DSL sources.

For each object created, the `name` proprty is injected, same as the key in the `map`.

At the end, emits the `'objects-created'` event.