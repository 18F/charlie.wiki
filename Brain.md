# Charlie developer documentation > Brain

The "brain" is a persistent key-value store that scripts can use to store
information across restarts/redeploys. The entire brain is kept in memory at
runtime, but writes to the database on every update. Values need to be
serializable to JSON in order to be stored, so that means no `Map`, `Set`, or
`Symbol` objects. Plain objects and arrays work well, though.

The "brain" is attached to the `app` object passed into scripts' default
exports, so you can generally access it with `app.brain`. Its methods can
also be imported directly for scripts that don't take an `app` object.

### initialize(...)

### get(...)

### set(...)