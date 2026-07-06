Operations define the actual API calls your adapter can make. Each operation is a template that gets compiled into a callable function, which you trigger via `ehr-adapter.core/invoke`.

## Fields Reference

| Key             | Type                 | Required? | Description                                                                                                                                           |
|-----------------|----------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:name`         | `Keyword`            | **Yes**   | Unique identifier for this operation. Used as the key when calling `invoke`.                                                                          |
| `:method`       | `Keyword`            | **Yes**   | HTTP method: `:get`, `:post`, `:put`, `:patch`, `:delete`, `:head`, `:options`.                                                                       |
| `:path`         | `String` or `Vector` | No        | URL path relative to `:base-url`. Can contain `:ref/...` placeholders. If omitted, the operation uses only `:base-url`.                              |
| `:auth?`        | `Boolean`            | No        | Whether this operation requires authentication. Defaults to `true`. Set to `false` for public endpoints.                                              |
| `:request`      | `Map`                | No        | Static request configuration: `:headers`, `:body`, `:query-params`, `:form-params`, `:content-type`, `:accept`, `:timeout-ms`.                      |
| `:transformers` | `Map`                | No        | Optional input/output transformers. Contains `:in` and/or `:out` vectors of functions. See [IO Transformers](#) for details.                         |
| `:description`  | `String`             | No        | Human-readable description of what this operation does. Purely informational.                                                                         |

## Dynamic References in Operations

Operations support `:ref/...` and `:ref?/...` placeholders in both `:path` and `:request`. These get resolved at runtime when you call `invoke`.

### Required vs Optional References

- **`:ref/your-key`** — Required. If missing when you call `invoke`, the engine throws an error before making the HTTP request.
- **`:ref?/your-key`** — Optional. If missing, the key is removed from the request entirely (no error).

**Example:**
```clojure
{:name        :get-patient
 :method      :get
 :path        ["Patient" :ref/patient-id]
 :request     {:headers {"X-Trace-Id" :ref/trace-id}
               :query-params {"_include" :ref?/include}}}

;; Calling it:
(ehr/invoke adapter :get-patient 
            {:patient-id "123"
             :trace-id "abc-456"})
;; => GET https://api.ehr.com/Patient/123?_include=... (if :include provided)
;;    Headers: X-Trace-Id: abc-456
```

## Invoking Operations

Use `ehr-adapter.core/invoke` with three arguments:

```clojure
(ehr/invoke adapter-instance operation-key runtime-context)
```

- **`adapter-instance`** — The map returned by `initialize`
- **`operation-key`** — The `:name` of the operation you want to call
- **`runtime-context`** — A map providing values for all `:ref/...` placeholders

**Example:**
```clojure
(def adapter (ehr/initialize ctx config))

(ehr/invoke adapter 
            :create-patient 
            {:patient-data {:name "John Doe" :birthDate "1990-01-01"}
             :trace-id "req-789"})
```

## Overriding Requests at Runtime

You can override or extend the static `:request` configuration by passing a `:request` key in the runtime context. This is useful for one-off customizations without defining separate operations.

**Example:**
```clojure
;; Operation definition
{:name        :search-patients
 :method      :get
 :path        "Patient"
 :request     {:query-params {"_count" "10"}}}

;; Override at runtime
(ehr/invoke adapter 
            :search-patients 
            {:request {:query-params {"_count" "50"  ;; Override _count
                                      :name "John"}} ;; Add new param
                       :headers {"X-Custom" "value"}} ;; Add headers
```

The runtime `:request` is **deep-merged** with the static configuration:
- Maps are merged recursively
- Vectors and scalars are replaced entirely
- `nil` values are stripped before sending the request

## Complete Example

```clojure
:operations [
  ;; Simple GET with no auth
  {:name        :get-metadata
   :method      :get
   :path        "metadata"
   :auth?       false
   :description "Retrieve server capabilities"}

  ;; GET with path parameter
  {:name        :read-patient
   :method      :get
   :path        ["Patient" :ref/patient-id]
   :description "Read a patient by ID"}

  ;; POST with body and query params
  {:name        :create-encounter
   :method      :post
   :path        "Encounter"
   :request     {:content-type :json
                 :query-params {"_format" "json"}}
   :description "Create a new encounter"}

  ;; Complex operation with multiple refs
  {:name        :search-observations
   :method      :get
   :path        "Observation"
   :request     {:query-params {"patient" :ref/patient-id
                                "code" :ref?/observation-code
                                "date" :ref?/date-range}
                 :headers {"Accept" "application/json"}}
   :description "Search for observations"}
]
```

## Important Gotchas

1. **Operation names must be unique** — The engine validates this at initialization time. If you have duplicate names, `initialize` will throw.

2. **`:auth? false` bypasses token refresh** — If you set `:auth? false`, the engine won't check if the token is expired before calling the operation. Use this only for truly public endpoints.

3. **Paths are relative to `:base-url`** — Don't include the full URL in `:path`. The engine constructs the full URL by combining `:base-url` + `:path`.

4. **`:ref/...` in `:path` must be in a vector** — You can't use refs in a string path. Use `["Patient" :ref/id]` instead of `"Patient/:id"`.

5. **Runtime context keys must match ref names** — If your operation has `:ref/patient-id`, you must pass `{:patient-id "..."}` in the runtime context (without the `:ref/` prefix).

## Related Topics

- **Grouping operations with shared prefixes:** When multiple operations share a common path prefix (e.g., all start with `"Patient/"`), you can use [OperationGroups](https://github.com/SamuelCarriles/ehr-adapter/wiki/Operation-Groups) to avoid repetition and improve organization.

- **Transforming input/output:** If you need to transform the context before execution or the response after execution, you can use [IO Transformers](https://github.com/SamuelCarriles/ehr-adapter/wiki/IO-Transformers) at the operation level.