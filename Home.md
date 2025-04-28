`doix-db` is an extension to the [doix](https://github.com/do-/node-doix) framework for working with relational databases. 

# tl;dr

Start a trivial Web service project with [doix-http](https://github.com/do-/node-doix-http/wiki), add a connection to [PostgreSQL](https://github.com/do-/node-doix-db-postgresql/wiki#tldr) or to [ClickHouse](https://github.com/do-/node-doix-db-clickhouse/wiki#tldr) and hack on.

# Description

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