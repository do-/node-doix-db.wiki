`DbObjectMap` is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant representing a collection of [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation)s:
* [merged](DbObjectMerger) from parts presented as distinct [modules](https://nodejs.org/dist/latest/docs/api/modules.html#requireid);
* and then converted to instances of [appropriated](DbObjectTypeDetector) classes, such as [DbTable](DbTable) and [DbView](DbView).

# Constructor

The standard [constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map) is totally overridden, there is no way to set the initial content to DbObjectMap.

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

# Methods
## load ()
This method scans through `loader.requireAll ()` result and for each `[name, module]` pair obtained:
* stores it by calling `set (name, module)` (with merging, see below);
* finally:
  * emits the `complete` event by means of [`merger`](ObjectMerger) for each existing entry;
  * replaces each value `v` with a new instance of a class chosen with `detector.getClass (v)`.

## set (key, value)
The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so for an existing `key`, the new `value` is [`merged`](DbObjectMerger) into the old one instead of overwriting it.

In this class, `set` is called internally by `load` and not intended for direct use.