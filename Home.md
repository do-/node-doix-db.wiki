`doix-db` is an extension to the [doix](https://github.com/do-/node-doix) framework for working with relational databases. 

# tl;dr

Start a trivial Web service project with [doix-http](https://github.com/do-/node-doix-http/wiki), add a connection to [PostgreSQL](https://github.com/do-/node-doix-db-postgresql/wiki#tldr) or to [ClickHouse](https://github.com/do-/node-doix-db-clickhouse/wiki#tldr) and hack on.

# Description

Basically, this is the common database interface for `doix`, the same as ODBC for Windows, JDBC for Java and so on. Like all those *DBCs, for each individual DBMS, it requires a vendor specific driver.

# Connecting & Using

In application modules, DB connections are available in form of [`DbClient`](https://github.com/do-/node-doix-db/wiki/DbClient) instances [injected](https://github.com/do-/node-doix/wiki#dependency-injection) as context properties, normally named `this.db`, `this.dbSource`, `this.dbArchive` and so on. Asynchronous methods can be called right away; initialization and cleanup are up to `doix` internals.
```js
const dt = await this.db.getScalar ('SELECT NOW()')
```

To make injection work, a corresponding [`DbPool`](https://github.com/do-/node-doix-db/wiki/DbPool) descendant instance must be registered in the hosting [Application](https://github.com/do-/node-doix/wiki/Application)'s `pools` with the same name:

```js
const {DbPoolPg} = require ('doix-db-postgresql')
// const {DbPoolCh} = require ('doix-db-clickhouse')

///...
      pools: {
        db        : new DbPoolPg (conf.db),       
//      dbArchive : new DbPoolCh (conf.dbArchive),
      },
///...
```

# Reference
* [DbLang](DbLang)
* [DbPool](DbPool)
  * [DbClient](DbClient)
    * [DbCall](DbCall)
* [DbModel](DbModel)
  * [DbSchema](DbSchema)
    * [DbObject](DbObject)
      * [DbRelation](DbRelation): [DbTable](DbTable), [DbView](DbView) (+[DbQueue](DbQueue))
        * [DbColumn](DbColumn)
          * [DbReference](DbReference)
          * [DbType](DbType)
            * [DbTypeArithmetic](DbTypeArithmetic)
              * [DbTypeArithmeticFixed](DbTypeArithmeticFixed)
              * [DbTypeArithmeticFloat](DbTypeArithmeticFloat)
              * [DbTypeArithmeticInt](DbTypeArithmeticInt)
            * [DbTypeCharacter](DbTypeCharacter)
            * [DbTypeTemporal](DbTypeTemporal)
              * [DbTypeDate](DbTypeDate)
              * [DbTypeTimestamp](DbTypeTimestamp)
        * [DbIndex](DbIndex)
        * [DbTrigger](DbTrigger)
      * [DbRoutine](DbRoutine): [DbProcedure](DbProcedure), [DbFunction](DbFunction)
        * [DbRoutineParameter](DbRoutineParameter)
    * [DbSchemaSource](DbSchemaSource)
      * [DbObjectMerger](DbObjectMerger)
* [DbQuery](DbQuery)
  * [DbQueryColumn](DbQueryColumn)
  * [DbQueryTable](DbQueryTable)
    * [DbQueryTableColumnComparison](DbQueryTableColumnComparison)
  * [DbQueryOr](DbQueryOr)
* [DbMigrationPlan](DbMigrationPlan)
* [DbCsvPrinter](DbCsvPrinter)