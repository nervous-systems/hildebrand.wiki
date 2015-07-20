These functions all use asynchronous channels in a more involved way than those
in [[hildebrand.streams]], and generally correspond to some sequence-returning
counterpart in the `streams` namespace.

As with [[hildebrand.channeled]], all of these functions require either `:limit`
or `:chan` to be specified, where `:limit`, per Dynamo, is the number of items
to fetch at a time.

Closing the returned channel will halt any processing.

# [list-streams!](http://docs.aws.amazon.com/dynamodbstreams/latest/APIReference/API_ListStreams.html)

```clojure
(list-streams! creds {:limit limit :table-name name}
  & [{:maximum max :chan chan :as batch-opts])
```

 - Specifying `:table-name` will confine the results to a particular table
 - Dynamo's upper value on `:limit` is 100

### Example

```clojure
(async/into []
  (async/take 2
    (list-streams! creds {:limit 25 :table-name :test-table})))
;; => [{:stream-arn "arn:aws:dynamodb:..."
;;      :table-name :test-table
;;      :stream-label "2015-07-20T17:00:43.188"}
;;     {:stream-arn "arn:aws:dynamodb:..."
;;      :table-name :test-table
;;      :stream-label "2015-07-20T17:00:51.257"}]
```

# get-shards!

```clojure
(get-shards! creds stream-arn {:limit limit ...}
  & [{:maximum max :chan chan :as batch-opts}])
```

 - This is a version of `describe-stream!` which returns a channel containing the results of paginating the shards
 - Dynamo's upper value on `:limit` is 100

## Example

```clojure
(<! (get-shards! creds stream-arn {:limit 100}))
=> {:shard-id "shardId-00000001437413237519-7b034fcc",
    :sequence-number-range [100000000000042013365N nil]}
```
 - The metadata of each shard contains the keys from the associated `describe-table!` result (e.g. `:key-schema`, `:stream-status`, etc.)