`doix-db` is an extension to the [doix](https://github.com/do-/node-doix) framework for working with relational databases. 

# tl;dr

Start a trivial Web service project with [doix-http](https://github.com/do-/node-doix-http/wiki), add a connection to [PostgreSQL](https://github.com/do-/node-doix-db-postgresql/wiki#tldr) or to [ClickHouse](https://github.com/do-/node-doix-db-clickhouse/wiki#tldr) and hack on.

# Description

Basically, this is the common database interface for `doix`, the same as ODBC for Windows, JDBC for Java and so on. Like all those *DBCs, for each individual DBMS, it requires a vendor specific driver.

For application developers, main entry point here is [`DbClient`](https://github.com/do-/node-doix-db/wiki/DbClient), which instances are [injected](https://github.com/do-/node-doix/wiki#dependency-injection) in the execution context (e. g. as `this.db`) and provide methods to invoke SQL statements (e. g. `await this.db.do ('DROP TABLE log')`).

To make it happen, a corresponding [`DbPool`](https://github.com/do-/node-doix-db/wiki/DbPool) instance must be registered as one of the hosting [Application](https://github.com/do-/node-doix/wiki/Application)'s `pools`.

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