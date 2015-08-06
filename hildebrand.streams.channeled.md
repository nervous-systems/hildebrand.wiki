These functions all use asynchronous channels in a more involved way than those
in [[hildebrand.streams]], and generally correspond to some sequence-returning
counterpart in the `streams` namespace.

As with [[hildebrand.channeled]], all of these functions require either `:limit`
or `:chan` to be specified, where `:limit`, per Dynamo, is the number of items
to fetch at a time.

Closing the returned channel will halt any processing.

# [list-streams!](http://docs.aws.amazon.com/dynamodbstreams/latest/APIReference/API_ListStreams.html)

```clojure
(list-streams! creds {:keys [limit table-name]}
  & [{:keys [maximum chan close?] :as batch-opts}])
```

 - Specifying `:table-name` will confine the results to a particular table
 - Dynamo's maximum `:limit` is 100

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
(get-shards! creds stream-arn {:keys [limit]}
  & [{:keys [maximum chan close?] :as batch-opts}])
```

 - This is a version of `describe-stream!` focused on paginating the stream's shards
 - Dynamo's maximum `:limit` is 100

## Example

```clojure
(<! (get-shards! creds stream-arn {:limit 100}))
;; => {:shard-id "shardId-00000001437413237519-7b034fcc",
;;     :sequence-number-range [100000000000042013365N nil]
;;     :open true]}
```
 - The metadata of each shard contains the keys from the associated `describe-table!` result (e.g. `:key-schema`, `:stream-status`, etc.)

# [get-records!](http://docs.aws.amazon.com/dynamodbstreams/latest/APIReference/API_GetRecords.html)

```clojure
(get-records! creds stream-arn shard-id iterator-type
  {:keys [limit sequence-number]} & [{:keys [chan close?] :as batch-opts}])
```

 - Retrieves a shard iterator and attempts to exhaust its records
 - Valid values for `iterator-type` are `:at-sequence-number`, `:after-sequence-number`, `:trim-horizon` and `:latest`.  The first two require a `:sequence-number` to be specified.
 - Whenever a subsequent iterator is returned (via `:next-shard-iterator`), it will be processed
 - Makes a large number of rapid HTTP requests when working through empty shards

## Example Result

```clojure
;; For stream-view-type :new-and-old-images

[:insert {:game-title "Super Mario", :user-id "moea"}]

[:modify
  {:game-title "Super Mario", :user-id "moea"}
  {:game-title "Super Mario", :user-id "moea", :update "yeah"}]

[:remove {:game-title "Super Mario", :user-id "moea", :update "yeah"}]]]
```

 - Individual values on channels are variants, either `:insert`, `:modify` or
   `:remove`
 - Each variant has the raw response keys in its metadata
