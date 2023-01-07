`DbEventLogger` is an [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant for tracking and logging database client's lifecycle.

It must be the default `eventLoggerClass` used by database pool objects. Application developers may replace it by another similar class but should never need to instantiate it directly.

Basically, it's a SQL + parameters formatter for log files.

# Methods
## `startMessage ()`
Returns `{level: 'info', message: prefix + '${sql} [${params}]'}`. The `sql`'s whitespace is normalized.

See also `finishMessage ()` and `errorMessage ()` in the [parent](https://github.com/do-/node-doix/wiki/EventLogger) class.