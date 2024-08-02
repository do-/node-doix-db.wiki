`DbQueue` is a [Queue](https://github.com/do-/node-doix/wiki/Queue) descendant bound to a [DbView](https://github.com/do-/node-doix-db/wiki/DbView). Its `maxPending` option is set to `1` forcibly.

This is the way to consider a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)) with the addition of the `ORDER BY` clause as a sequence of objects similar to, say, parsed incoming HTTP requests and so, the data source for a sequence of [Job](https://github.com/do-/node-doix/wiki/Job)s.

`DbQueue`'s [.peek ()](https://github.com/do-/node-doix/wiki/Queue#peek-job) implementation fetches the first record from the related `.view` respecting the `.order`. To prevent infinite looping, each [Job](https://github.com/do-/node-doix/wiki/Job) created must modify its source database record to exclude it from the VIEW (e. g. UPDATE some status field or just DELETE completely), so calling [.check ()](https://github.com/do-/node-doix/wiki/Queue#check-) once will lead to executing a sequence of `Jobs` until the view gets empty or a fatal error occurs.

# Constructor
Never to be called directly. Instances of this class are inner to [DbView](https://github.com/do-/node-doix-db/wiki/DbView) ones.

# Properties

See [JobSource's Properties](https://github.com/do-/node-doix/wiki/JobSource#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |-- |
| `view` | [DbView](https://github.com/do-/node-doix-db/wiki/DbView) | The data source to `peek` in
| `order` | `String` | The `ORDER BY` clause for selecting records to process first| For FIFO semantics, oldest first

# Methods
## `peek (job)`
Finds the `job`'s connection to the database corresponding to `view.model.db` and uses its .`peek (queue)` to fetch the next request parameters.