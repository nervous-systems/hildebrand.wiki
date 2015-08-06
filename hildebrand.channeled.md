These functions all use asynchronous channels in a more involved way than those
in [[hildebrand.core]], and generally correspond to some sequence-returning
counterpart in the core namespace.

The general pattern for the outgoing functions is

``` clojure
(operation! creds ... dynamo-opts
  & [{:keys [chan close? maximum] :as page-opts}])
```

`dynamo-opts` is operation-dependent, however its `:limit` key applies to all
operations.  Note that following Dynamo's convention, `:limit` means
per-fetch/page, not total.

`page-opts` can be supplied with values for `:chan` (output channel), `:close?`
(close output channel on termination), and `:maximum` (total number of items).
Either `:limit` or `:chan` must be supplied for the outgoing operations below
(`query!`, `scan!` & `list-tables!`).

Closing the returned channel will halt any processing.

# [query!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)

```clojure
(query! creds table-name where
  {:keys [limit filter select project sort index] :as dynamo-opts}
  & [{:keys [chan close? maximum] :as page-opts}])
```

- `where` is a map of column names to variants, e.g. `{hash-key [:= "value"] range-key [:< 6]}`
 - In addition to comparison operators, `:begins-with` and `:between` are supported
 - As per Dynamo, there must be at least a hash-key constraint, which is required to be a simple equality check
 - See [[Conditional Operations]] for `:filter` syntax
- Either `:limit` (`dynamo-opts`) or `:chan` (`page-opts`) is required
- Returns a channel which will receive matching items from Dynamo, `:limit` at a time, with channel consumption triggering the retrieval of further results.
- The channel will close once the query is exhausted, or on error.  The error will be written to the channel (as an `ExceptionInfo` instance) prior to closing.
- If only `:chan` is supplied, Dynamo's default `:limit` is *a megabyte's worth of items* at a time

## Examples

```clojure
;; Constrained only by hash key, 10 at a time
(async/into [] (query! creds :games {:user-id [:= "moea"]} {:limit 10}))
;; => [{:game-title "Donkey Kong", :user-id "moea", :score 10}
;;     {:game-title "Super Mario Bros.", :user-id "moea", :score 50}
;;     {:game-title "Super Metroid", :user-id "moea", :score 15}]

;; By hash and range key
(query! creds :games
        {:user-id [:= "moea"] :game-title [:begins-with "Super "]}
        {:limit 10})

;; More options
(async/into []
  (query! creds :games
          {:user-id [:= "moea"]}
          {:filter [:< [:score] 50]
           :project [:score]
           :sort :desc}
          {:chan (async/chan 10 (map :score))}))
;; => [15 10]
```

# [scan!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Scan.html)

```clojure
(scan! creds table-name
  {:keys [limit filter index segment segments select project consistent]
   :as dynamo-opts}
  & [{:keys [chan close? maximum] :as page-opts}])
```

- Behaviour very similar to `query!`, above, with no key constraints
- As with `query!`, either `:limit` (`dynamo-opts`) or `:chan` (`page-opts`) is required

## Examples

```clojure
(scan! creds
       :games
       {:filter [:and
                 [:between [:score] 15 50]
                 [:contains [:game-title] "Super"]]
        :limit 10
        :consistent true})
```

# [list-tables!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_ListTables.html)

```clojure
(list-tables creds {:keys [limit]}
  & [{:keys [chan close? maximum] :as page-opts}])
```

 - Returns a channel containing keyword table names
 - If a `:limit` isn't specified, a channel must be provided as `:chan` in `page-opts`
 - 100 is the upper limit allowed by Dynamo

# batching-puts

```clojure
(batching-puts creds &
  [table {:keys [period-ms threshold in-chan error-chan close?]
          :as batch-opts}])
```

- Returns a map containing `:in-chan` and `:error-chan` keys
- Writes to `:in-chan` are batched together before being sent to Dynamo
 - If `table` is specified, bare items are expected on `:in-chan`
 - Otherwise, pairs of `[table-name item]`
- In the event of an error, consumption of `in-chan` will pause until the exception is accepted by `error-chan`.  This can be modulated by supplying a buffered error channel.
- As with `batch-write-item!`, if an error is of `:type` `:unprocessed-items`, the relevant items will be under the error's `:unprocessed` key.
- Closing `:in-chan` will dispatch any currently accumulated batch, then halt further processing.

## batch-opts
 - `in-chan` Input channel, defaults to unbuffered
 - `error-chan` Error output channel, defaults to unbuffered
 - `period-ms`  The maximum interval for which to anticipate another write.  Defaults to 200ms.
 - `threshold`  Maximum batch size.  Defaults to 25, the maximum Dynamo permits in a single `batch-write-item` request
 - `close?` Determines whether `error-chan` is closed on completion

## Examples

```clojure
(let [{:keys [in-chan error-chan]}
      (batching-writes creds {:table :characters})]
  (go-loop []
    (when-let [error (<! error-chan)]
      (when (-> error ex-data :type (= :unprocessed-items))
        ;; oops
        ...)
      (recur)))
  (go
    (>! in-chan {:name "Bertie Wooster"})
    (>! in-chan {:name "Hildebrand 'Tuppy' Glossop"})
    (close! in-chan)))
```

# batching-deletes

```clojure
(batching-deletes creds &
  [table {:keys [period-ms threshold in-chan error-chan close?]
          :as batch-opts}])
```

 - Behaviour is identical to `batching-puts`, with the obvious difference that
   items will be deleted, rather than inserted
