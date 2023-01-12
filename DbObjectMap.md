`DbObjectMap` is a [ModuleMap](https://github.com/do-/node-doix/wiki/ModuleMap) descendant representing a collection of [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation)s:
* [merged](DbObjectMerger) from parts presented as distinct [modules](https://nodejs.org/dist/latest/docs/api/modules.html#requireid);
* and then converted to instances of [appropriated](DbObjectTypeDetector) classes, such as [DbTable](DbTable) and [DbView](DbView).

# Constructor

It basically falls back to [ModuleMap](https://github.com/do-/node-doix/wiki/ModuleMap)'s one:

```js
const myDbObjectMap = new DbObjectMap ({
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
The only parameter here is a bag of options where:
* `dir`, `ext`, and `watch` are passed to the [ModuleLoader](ModuleLoader) constructor, which result is stored as the `loader` property;
* these two options are stored as is:
  * `merger`, a new [DbObjectMerger](DbObjectMerger) by default;
  * `detector`, a new [DbObjectTypeDetector](DbObjectTypeDetector) by default.
