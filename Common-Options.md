## `:capacity`

Most functions accept a `:capacity` option, with valid
values `:indexes`, `:total` & `:none` - the latter being the default.  If this
key is specified (and the top-level response is non-nil) its metadata will
contain a `:capacity` key.

## `:metrics`

Similar to `:capacity`, with a value of either `:size`, or `:none`.  If
specified, will populate the response's metadata with statistics about any
collections modified by the operation.

## `:project`

Used to include a subset of an items columns in a query result, e.g. `{:project
[:#name :age]}`.  Column names which clash with [Dynamo reserved
words](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html)
are required to be hash-prefixed in `:project`.

## `:return`

Used to alter the return value of a write.  Valid values:

 - `delete-item!` - `:none`, or `:all-old`.
 - `put-item!` - `:none`, or `:all-old`.
 - `update-item!` - `:none`, `:all-old`, `:all-new`, `updated-old` or `:updated-new`.

## `:when`, `:filter`

See [[Conditional Operations]].
