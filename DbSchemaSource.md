`DbSchemaSource` is a [ModuleMap](https://github.com/do-/node-doix/wiki/ModuleMap) descendant used to fill in a [DbSchema](DbSchema) from source files.

# Constructor

```js
const myDbSchemaSource = new DbSchemaSource ({
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
  },
// ext: '.js',
// merger: new myDbObjectMerger (someMergingOptions)
})
```

The `schema` and `merger` options (a new [DbObjectMerger](DbObjectMerger) by default) are stored as is.

`dir`, `ext`, and `filter` are passed to the [ModuleLoader](ModuleLoader) constructor, which result is stored as the `loader` property.


# Methods
## load ()
This method scans through `loader.requireAll ()` result and for each `[name, module]` pair obtained:
* stores it by calling `set (name, module)` (with merging, see below);
* emits the `'complete'` event by means of [`merger`](ObjectMerger) for each existing entry;
* finally calls `schema.add ()` for each resulting key-value pair. 
 
## set (key, value)
The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so for an existing `key`, the new `value` is [`merged`](DbObjectMerger) into the old one instead of overwriting it.

In this class, `set` is called internally by `load` and not intended for direct use.