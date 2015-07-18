## [create-table!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_CreateTable.html)

```clojure
(create-table! creds table-spec)
```

 - The returned channel will contain a single map representing the created, or
   creating table

### Examples



```clojure
(def create-local-index
  {:name :game-by-user-id-timestamp
   :keys [:user-id :timestamp]
   :project [:include [:data]]})

(def create-global-index
  {:name :game-by-title-timestamp
   :keys [:game-title :timestamp]
   :project [:keys-only]
   :throughput {:read 1 :write 1}})

(create-table!
 {:table :games
  :throughput {:read 1 :write 1}
  :attrs {:user-id :string :game-title :string :timestamp :number}
  :keys  [:user-id :game-title]
  :indexes
  {:local
   [create-local-index]
   :global
   [create-global-index]}})
```


## [get-item!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_GetItem.html)

```clojure
(get-item!
  creds
  table-name
  {hash-key-attr ... [range-key-attr ...]}
  {:consistent false
   :project [:column :#reserved ...]})
```

 - In `:project`, hash-prefixed column names are used to avoid conflicting with
Dynamo's [extensive list of reserved
words](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html).
 - The resulting channel will hold either a single map, or nothing.

### Example

```clojure
(put-item!
 creds :hildebrand-test-table
 {:name "Tony Wilson" :occupation "Host"})
...
(get-item!
 creds :hildebrand-test-table
 {:name "Tony Wilson"}
 {:project [:#name]}) ;; -> {:name "Tony Wilson"}
```
(`name` is reserved, hence the hash)

## [put-item!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)

```clojure
(put-item!
  creds
  table-name
  {attr ...}
  {:when [op arg ...]
   :return :none})
```

 - Valid values for `:return` are `:none` and `:all-old`.  Default is `:none`.

### Conditions

`:when` is a nest of vectors, describing conditions which are required to hold
for the put operation to succeed.  In addition to `:and`, `:or` & `:not`, the
supported operations are:

 - `[:begins-with path substring]`
 - `[:exists path]`
 - `[:contains path substring-or-set-member]`
 - `[:in path [v1 v2 .. v100]]`
 - `[:between path lo hi]`
 - `:<`, `:<=`, `:=`, `:>`, `:>=`, `:<>`

#### Paths

Paths are vectors describing locations within an item --- a top-level attribute
`[:attr]`, or nested value `[:attr :key]`, `[:list-attr 0 :list-key 2]`.

Generally, the operators will interpret a vector passed as the first argument to
be an attribute path, and a vector as the second to be a literal.

In the rare cases when it's necessary, explicitly distinguishing attribute paths
from literal vectors can be done with the `#hildebrand/path` and
`#hildebrand/literal` reader tags (or by applying metadata).

```clojure
[:and
 [:<= [:age] 34]
 [:in [:age] [30 33 34]]
 [:not [:in [:age] #{30 34}]]
 [:or
  [:begins-with [:hobby] "St"]
  [:begins-with [:hobby] "Tro"]]]

[:and
  [:or
   [:between [:age] 10 30]
   [:between [:age] 33 40]]
 [:exists [:garbage]]]

[:= 30 30]

[:= [:data :age] 30]

```

### Examples

```clojure
(put-item!
 creds
 :curries
 {:name "Jalfrezi"
  :region "Pakistan"
  :spiciness 4
  :allergens #{"clove" "cinnamon"}
  :ingredients {"onion" 2 "tomato" 3 "chili" 2}})
```

## [update-item!](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_UpdateItem.html)

```clojure
(update-item!
 creds
 :hildebrand-test-table
 {hash-key-attr ... [range-key-attr ...]}
 update-map
 {:return :none
  :when condition
  :metrics :none})
```

 - For this operation, valid `:return` values are `:all-old`, `:all-new`,
`:updated-old`, `:updated-new` and `:none`.
 - The returned channel will contain no value by default.  If `:return` is
other-than `:none`, the channel will contain a single map value.
 - The semantics of `:when` are identical to `put-item!`

### Update Map

`update-map` is a nested map describing locations within the item, and
specifying operations we'd like to perform on them.  Supported operations:

 - `[:inc n]`
 - `[:dec n]`
 - `[:init value]`
 - `[:set value]`
 - `[:remove]`
 - `[:concat value]`

As Dynamo has different operators for adding to sets and lists, the single
operation `:concat` expands into either `:add` or `:set` depending on whether
its value is a set, or some other sequence type.  `:init` expands into a `:set`
which will only be performed if the attribute doesn't already exist.

The `#hildebrand/path` tag, or `:hildebrand/path` metadata can be applied to the
values of many of the operators above, indicating that the value is to be
interpreted as a path on the same item, rather than a literal vector.

```clojure
{:top-level [:init []]}
;; Integer keys are used to refer to list elements
{:top-level {0 [:set 5]}}
{:top-level [:concat [6 7 8]]}
{:top-level {1 [:remove]}}

;; Set second element of list to value of "name" attribute
{:top-level {1 [:set #hildebrand/path [:name]]}}
```

### Examples

```clojure
(update-item!
 creds
 :curries
 {:name "Jalfrezi"}
 {:ingredients {:onion [:inc 4] :tomato [:remove]}
  :allergens   [:concat #{"mustard" "nuts"}]
  :delicious   [:init true]}
 {:when [:and
          [:< [:ingredients :onion] [:ingredients :tomato]]
          [:contains [:allergens] "clove"]]})
```
