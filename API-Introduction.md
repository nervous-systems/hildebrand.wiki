Most of the functions in [[hildebrand.core]] correspond directly to their Dynamo
counterparts (and are identically named) though the representations used for
parameters differ significantly from the Dynamo API.  The signature of all of
the Dynamo operations in Hildebrand is as follows:

```clojure
(operation-name! creds [top-level-args ...] & [optional])
```

If using the library with Clojure, blocking/double-bang versions of each
`hildebrand.core` function is available, e.g. `update-item!!`, etc.

## Types

### Numbers

Dynamo is unable to represent numbers with more than 38 digits of precision.  An
error will be thrown client-side if an attempt is made to insert an
unrepresentable number.

In Clojure, all numbers retrieved from Dynamo will be typed as either
`BigInteger` or `BigDecimal`, and can be inserted as any common numeric type
(`Long`, `Double`, `Integer`, `Float`, `BigInteger`, `BigDecimal`).

In Node/Clojurescript, [bignumber.js](https://github.com/MikeMcl/bignumber.js/)
is used for wrapping numbers pulled out of Dynamo.  To adjust for the
awkwardness of comparing these with their input values, Javascript `Number`
instances are used for integer values having <= 15 digits of precision.  I'm
open-minded about other approaches.

### Keywords

In most places where things are being named (tables, attributes, indexes, etc.)
keywords may be used in place of strings, and will be retrieved as keywords when
the equivalent representations are being loaded from Dynamo.

Map keys (i.e. within objects of type `:map`), and members of `:string-set`
attributes will be keywordized when retrieved.

## Input

`creds`, as per [eulalie](https://github.com/nervous-systems/eulalie), is a map
typically containing `:access-key` and `:secret-key`, and, optionally `:token`
(for time-delimited credentials) / `:region` (e.g. "us-west-1").

After creds, each function accepts zero or more operation-specific
arguments (e.g. table name, key specification, etc.) in addition to the final
argument - a map of keywords to option values. Some of these apply to multiple
functions:

#### `:capacity`

Most functions accept a `:capacity` argument, with valid
values `:indexes`, `:total` & `:none` --- the latter being the default.  If this
key is specified, and the top-level response is non-nil, its metadata will
contain a `:capacity` key.

####  `:metrics`

Similar to `:capacity`, with a value of either `:size`, or `:none`.  If
specified, will populate the response's metadata with statistics about any
collections modified by the operation.

#### `:when`, `:filter`

See [[Conditional Operations]].

## Output

All of the basic functions in [[hildebrand.core]] return a channel containing no
values, or a single value.  If present, the value will be of some collection
type, or an `ExceptionInfo` instance, wrapped around a map with `:type` and
`:message` keys.  The `:type` values associated with errors are keywords
obtained directly from the Dynamo API, complete with the `-exception` or
`-error` suffix.  The two abbreviations employed are:

 - `:resource-not-found` (e.g. describing non-existent table)
 - `:conditional-failed` (precondition failure prevented a conditional write from succeeding)

There is also a Hildebrand-defined error type:

 - `:unprocessed-items`

Which will be thrown if a batch operation doesn't entirely complete.

The paged functions in [[hildebrand.page]] return channels comprised of multiple
individual maps.  Errors, when they occur, will be placed on the output channel
alongside the successful results, in the same format as above.

## Names

Hildebrand uses the type names `:string`, `:number`, `:list`, `:binary`,
`:number-set`, `:string-set`, `:binary-set`, `:map`, `:null` and `:boolean`,
rather than Dynamo's abbreviations.