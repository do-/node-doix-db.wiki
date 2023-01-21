`DbObjectTypeDetector` is a helper object used by [DbObjectMap](DbObjectMap) for choosing the class to instantiate based on the content of loaded modules.

# Constructor

Base `DbObjectTypeDetector` doesn't implement any. But descendant classes may put here some functionality.

# Methods

## `getClass (o)`

Returns the database object class based on the content of the provided plain object `o`. In the default implementation:

* unless `o` is an Object with `columns` property set, throws an error;
* returns [DbView](DbView) if the `sql` property is present;
* returns [DbTable](DbTable) otherwise.

## `create (o)`

Returns the new instance of a class `getClass (o)` with `(o)` passed to the constructor.