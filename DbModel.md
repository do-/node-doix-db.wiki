`DbModel` is an object representing the logical structure of a database. As of this writing, this is only a container for a [DbObjectMap](DbObjectMap).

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

# Methods
## loadModules ()
This synchronous method load database object definitions given as modules. Basically calls `map.load ()`.