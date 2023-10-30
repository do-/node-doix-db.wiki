This internal method is the limited version of `getArray` for the case where there is no need to issue an extra `SELECT COUNT(*)...` to get the total number of rows without the `LIMIT` clause.

Basically this is a wrapper around [DbCall.exec ()](https://github.com/do-/node-doix-db/wiki/DbCall#exec) guaranteeing a finite positive `maxRows`: 1000 by default.