The signature of all of the Dynamo operations in Hildebrand is as follows:

```clojure
(operation-name! creds [top-level-args ...] & [optional])
```

`creds`, as per [eulalie](https://github.com/nervous-systems/eulalie), is a map typically containing `:access-key` and `:secret-key` keys, though optionally `:token` (for time-delimited credentials) and `:region` (e.g. "us-west-1").

After creds, each function has zero or more top-level arguments (e.g. table name, key
specification, etc.) in addition to the final argument --- a map of keywords to
option values. Some of these apply to multiple functions:

#### `:capacity`

Most functions accept a `:capacity` argument, with valid
values `:indexes`, `:total` & `:none` --- the latter being the default.  If this
key is specified, and the top-level response is non-nil, its metadata will
contain a `:capacity` key.

####  `:metrics`

Similar to `:capacity`, with a value of either `:size`, or `:none`.  If
specified, will populate the response's metadata with statistics about any
collections modified by the operation.

#### `:when`

See [Conditional Operations]