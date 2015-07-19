## `:capacity`

Most functions accept a `:capacity` option, with valid
values `:indexes`, `:total` & `:none` --- the latter being the default.  If this
key is specified, and the top-level response is non-nil, its metadata will
contain a `:capacity` key.

##  `:metrics`

Similar to `:capacity`, with a value of either `:size`, or `:none`.  If
specified, will populate the response's metadata with statistics about any
collections modified by the operation.

## `:when`, `:filter`

See [[Conditional Operations]].
