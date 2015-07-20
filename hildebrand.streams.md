Functions for working with [Dynamo Streams
API](http://aws.amazon.com/dynamodb/faqs/#streams).  Function names are linked
to the corresponding AWS API documentation.

# [describe-stream!](http://docs.aws.amazon.com/dynamodbstreams/latest/APIReference/API_DescribeStream.html)

```clojure
(describe-stream! stream-arn & [{:limit limit ...}])
```

- `limit` applies to the list of shards included in the response.
- For the purpose of enumerating the shards in a stream, see `get-shards!` in [[hildebrand.streams.channeled]].

## Example Response
```clojure
{:stream-arn "arn:aws:dynamodb:...",
 :creation-request-date-time 1437398764358,
 :key-schema [:user-id :game-title],
 :shards
 [{:sequence-number-range [100000000000042013365N nil],
   :shard-id "shardId-00000001437398769772-bd6e16aa"}],
 :stream-label "2015-07-20T13:26:04.362",
 :stream-status :enabled,
 :stream-view-type :new-and-old-images,
 :table-name :hildebrand-test-table-indexed}
```

- As with the Dynamo functions in [[hildebrand.core]], the key schema
   representation is either `[hash-key]` or `[hash-key range-key]`
- Shard sequence numbers are represented as vectors or `[start end]`, with end `nil`
   for open shards.  Sequence numbers are parsed as bigints.