`DbPool` is a [`doix` ResourcePool](https://github.com/do-/node-doix/wiki/ResourcePool) of connections to a database, an ancestor for database driver wrappers.

All derived pools are presumed to be transaction safe, so:
* every connection just came from a pool is in auto commit mode (`db.txn === null`);
* prior to releasing, any unfinished transactions are rolled back automatically.

# Constructor
This is an abstract class, so the constructor must be invoked only in descendants, as `super ()`.

```js
super ({
//  logger: ConsoleLogger.DEFAULT,
//  eventLoggerClass: require ('MySpecialDbLogger'),
})
```

## Options
| Name | Description
| ------------- | ------------- |
| `logger` | A [winston](https://github.com/winstonjs/winston) like Logger object. Unless mentioned, all output goes to containing [Job](https://github.com/do-/node-doix/wiki/Job)'s loggers.
| `trackerClass` | An [LifeCycleTracker](https://github.com/do-/node-doix/wiki/LifeCycleTracker) descendant class to create for each new call instance. By default, [DbCallTracker](https://github.com/do-/node-doix-db/wiki/DbCallTracker) is used.

# Properties
| Name | Description
| ---- | ---------- |
| `logger` | Copy of the `logger` constructor option
| `eventLoggerClass` | Copy of the `eventLoggerClass` constructor option or [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) by default
| `model` | a [DbModel](DbModel) representing the database structure
| `lang` | a [DbLang](DbLang) representing the database language dialect
| `shared` | A [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) of property names to inject into each resource created. By default, contains `'model'` and `'lang'`.

# Methods
## `onAcquire (db)`
This asynchronous method is registered with the `acquire` event and thus is executed before any asynchronous requests to the connection freshly acquired in the context of a [Job](https://github.com/do-/node-doix/wiki/Job). Does nothing in the base implementation. Reserved for transaction auto start, setting variables etc.