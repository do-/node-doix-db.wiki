is a [`doix` ResourcePool](https://github.com/do-/node-doix/wiki/ResourcePool) of connections to a database, an ancestor for database driver wrappers.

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
| `eventLoggerClass` | An [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant class to create for each new client instance. By default, [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) is used.

# Properties
| Name | Description
| ---- | ---------- |
| `logger` | Copy of the `logger` constructor option
| `eventLoggerClass` | Copy of the `eventLoggerClass` constructor option or [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) by default
| `model` | a [DbModel](DbModel) representing the database structure
| `globals` | an object of properties to be injected in each resource as is. For function valued properties, this works like using mixins.

# Methods
## `setModel (model)`
This synchronous method, used by the constructor, set the argument value both as the `model` property and as `globals.model`: to be injected in all resources produced.