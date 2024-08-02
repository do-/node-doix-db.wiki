`DbQueue` is a [Queue](https://github.com/do-/node-doix/wiki/Queue) descendant bound to [DbView](https://github.com/do-/node-doix-db/wiki/DbView).

Instances of this class produce [Job](https://github.com/do-/node-doix/wiki/Job)s using records from the underlying SQL view as request parameters.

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