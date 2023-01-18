`DbModel` is an object representing the logical structure of a database. As of this writing, this is only a container for a [DbObjectMap](DbObjectMap).

# Constructor

The only parameter is passed directly to [DbObjectMap](DbObjectMap).

```js
const myModel = new DbModel ({
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
//    live: false,
  },
// ext: '.js',
// watch: false,
// merger: new myDbObjectMerger (someMergingOptions)
// detector: new myDbObjectTypeDetector (someTypeDetectingOptions)
})
```

# Properties

| Name | Type | Description
| ------| -- |-- |
| `map` | [DbObjectMap](DbObjectMap) | Collection of [DbRelation](DbRelation)s of the database described

# Methods
## loadModules ()
This synchronous method load database object definitions given as modules. Basically calls `map.load ()`.