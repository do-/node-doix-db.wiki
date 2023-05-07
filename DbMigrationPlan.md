`DbMigrationPlan` is an object implementing basic functionality for building a sequence of SQL statements necessary to make the database structure and content comply with a given [DbModel](DbModel) requirements.

# Constructor
Not to be called directly. Use [createMigrationPlan](createMigrationPlan) instead.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `db` | [DbClient](DbClient) | The database connection this migration plan is bound to
| `lang` | [DbLang](DbLang) | The SQL generator. Copy of `db.lang`
| `model` | [DbModel](DbModel) | The related database model instance. Copy of `db.model`
| `toBe` | [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) {string => [DbObject](DbObject)} | The required database state. Copy of `db.model.map`
| `asIs` | [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) {string => [DbObject](DbObject)} | The known existing database state. 

# Events
| Name | Description | Default handler
| ------| -- | -- |
| `existing` | Emitted by `load*` methods for each discovered database object which name is present in `toBe` map | Add it to `asIs` map
| `unknown` | Emitted by `load*` methods for each discovered database object not in `toBe` map | None (reserved for application housekeeping)

# Methods
## loadExistingTables
This asynchronous method invokes `db.getStreamOfExistingTables` (implemented separately for each DBMS) and scans through its results emitting either `existing` or `unknown` events. The default `existing` handler adds the table description to `asIs` map, so by the end of execution `asIs` must contain descriptions of all tables required by `toBe` and actually present in the database.