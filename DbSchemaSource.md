`DbSchemaSource` is a [ModuleMap](https://github.com/do-/node-doix/wiki/ModuleMap) descendant used to fill in a [DbSchema](DbSchema) from source files.

# Constructor

```js
const myDbSchemaSource = new DbSchemaSource ({
    schema, 
    root: '/opt/myProject', // or ['/opt/myProject', ...]
//  filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
//  dir: {
//    root: ..., 
//    filter: ...,
//  },
// ext: '.js',
// merger: new myDbObjectMerger (someMergingOptions)
})
```

## Options
| Name | Type | Description
| ------| -- |-- |
| `schema` | [DbSchema](DbSchema) | The schema this source is for
| `root` | `String` or `[String]` | Absolute path(s) to read sources from
| `filter` | `(String, Array) => Boolean` | An indicator function to filter relative paths (the 1st parameter is the path string, the 2nd is same string split by path separators)
| `dir` | `{root, filter}` | Alternative form of providing these two options
| `ext` | `String` | File extension to check for (aside from `filter`)
| `merger` | [ObjectMerger](https://github.com/do-/node-doix/wiki/ObjectMerger)| An instance of custom object merger, in case when the default [DbObjectMerger](DbObjectMerger) is not enough

The `root`, `filter`, `dir` and `ext` options are passed to the [ModuleLoader](https://github.com/do-/node-doix/wiki/ModuleLoader) constructor.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `loader` | [ModuleLoader](https://github.com/do-/node-doix/wiki/ModuleLoader) | the directory scanner
| `merger` | [ObjectMerger](https://github.com/do-/node-doix/wiki/ObjectMerger) | the object used to merge the content of equally named modules found in different directories

# Methods
## load ()
This method scans through `loader.requireAll ()` result and for each `[name, module]` pair obtained:
* stores it by calling `set (name, module)` (with merging, see below);
* emits the `'complete'` event by means of [`merger`](ObjectMerger) for each existing entry;
* finally calls `schema.add ()` for each resulting key-value pair. 
 
## set (key, value)
The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so for an existing `key`, the new `value` is [`merged`](DbObjectMerger) into the old one instead of overwriting it.

In this class, `set` is called internally by `load` and not intended for direct use.