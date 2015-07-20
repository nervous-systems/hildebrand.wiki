These functions all use asynchronous channels in a more involved way than those
in [[hildebrand.streams]], and generally correspond to some sequence-returning
counterpart in the `streams` namespace.

As with [[hildebrand.channeled]], all of these functions require either `:limit`
or `:chan` to be specified, where `:limit`, per Dynamo, is the number of items
to fetch at a time.

# [list-streams!](http://docs.aws.amazon.com/dynamodbstreams/latest/APIReference/API_ListStreams.html)

```clojure
(list-streams! creds {:limit limit :table-name name}
  & [batch-opts])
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