When multiple operations share a common path prefix, repeating that prefix in every operation definition creates unnecessary duplication and makes the configuration harder to maintain. OperationGroups solve this by letting you define the prefix once and group related operations under it.

## What Problem Do They Solve?

**Without OperationGroups:**
```clojure
:operations [{:name   :search-patients
              :method :get
              :path   ["v1" "Patient"]
              :request {:query-params {"name" :ref?/name}}}
             
             {:name   :read-patient
              :method :get
              :path   ["v1" "Patient" :ref/patient-id]}
             
             {:name   :create-patient
              :method :post
              :path   ["v1" "Patient"]
              :request {:body :ref/patient-data}}
             
             {:name   :update-patient
              :method :put
              :path   ["v1" "Patient" :ref/patient-id]
              :request {:body :ref/patient-data}}
             
             {:name   :delete-patient
              :method :delete
              :path   ["v1" "Patient" :ref/patient-id]}]
```

Notice how `"v1" "Patient"` is repeated five times. If you need to change it to `"v2" "Patient"`, you have to update every single operation.

**With OperationGroups:**
```clojure
:operations [{:prefix ["v1" "Patient"]
              :operations [{:name   :search-patients
                            :method :get
                            :request {:query-params {"name" :ref?/name}}}
                           
                           {:name   :read-patient
                            :method :get
                            :path   [:ref/patient-id]}
                           
                           {:name   :create-patient
                            :method :post
                            :request {:body :ref/patient-data}}
                           
                           {:name   :update-patient
                            :method :put
                            :path   [:ref/patient-id]
                            :request {:body :ref/patient-data}}
                           
                           {:name   :delete-patient
                            :method :delete
                            :path   [:ref/patient-id]}]}]
```

The prefix is defined once, and each operation only specifies its unique path segment (if any).

## Structure

An OperationGroup is a map with two keys:

| Key           | Type                 | Required? | Description                                                                                                                                           |
|---------------|----------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:prefix`     | `String` or `Vector` | **Yes**   | The shared path prefix. Can contain `:ref/...` placeholders.                                                                                          |
| `:operations` | `Vector`             | **Yes**   | A vector of operations or nested OperationGroups. Must contain at least one element.                                                                  |

## How Path Concatenation Works

When the engine compiles operations, it concatenates the group's `:prefix` with each operation's `:path`:

- **Operation with `:path`**: `prefix + operation-path`
- **Operation without `:path`**: `prefix` only

**Example:**
```clojure
{:prefix ["v1" "Patient"]
 :operations [{:name   :search-patients
               :method :get
               :request {:query-params {"name" :ref?/name}}}
              ;; Compiles to: GET /v1/Patient?name={name}
              
              {:name   :read-patient
               :method :get
               :path   [:ref/patient-id]}
              ;; Compiles to: GET /v1/Patient/{patient-id}
              
              {:name   :search-by-name
               :method :get
               :path   ["_search"]
               :request {:query-params {"name" :ref/name}}}
              ;; Compiles to: GET /v1/Patient/_search?name={name}
              ]}
```

## Nesting Groups

OperationGroups can be nested arbitrarily deep. Each level adds its prefix to the accumulated path.

**Example:**
```clojure
:operations [{:prefix "FHIR"
              :operations [{:name   :get-metadata
                            :method :get
                            :path   "metadata"}
                           ;; Compiles to: GET /FHIR/metadata
                           
                           {:prefix "R4"
                            :operations [{:prefix "Patient"
                                          :operations [{:name   :read-patient
                                                        :method :get
                                                        :path   [:ref/patient-id]}]}
                                         ;; Compiles to: GET /FHIR/R4/Patient/{patient-id}
                                         
                                         {:prefix "Observation"
                                          :operations [{:name   :search-observations
                                                        :method :get
                                                        :request {:query-params {"patient" :ref?/patient-id}}}]}
                                         ;; Compiles to: GET /FHIR/R4/Observation?patient={patient-id}
                                         ]}]}]}
```

## Operations Without `:path`

If all operations in a group point to the same endpoint but differ only by HTTP method, you can omit `:path` entirely:

```clojure
{:prefix "DocumentReference"
 :operations [{:name   :create-document
               :method :post
               :request {:body :ref/resource}}
              ;; POST /DocumentReference
              
              {:name   :search-documents
               :method :get
               :request {:query-params {"subject" :ref?/subject}}}
              ;; GET /DocumentReference?subject={subject}
              
              {:name   :delete-document
               :method :delete
               :path   [:ref/document-id]}]
              ;; DELETE /DocumentReference/{document-id}
```

## Dynamic References in Prefixes

The `:prefix` can contain `:ref/...` placeholders, just like operation paths. These get resolved at runtime from the context passed to `invoke`.

**Example:**
```clojure
{:prefix ["v1" :ref/tenant-id "Patient"]
 :operations [{:name   :read-patient
               :method :get
               :path   [:ref/patient-id]}]}

;; Calling it:
(ehr/invoke adapter :read-patient {:tenant-id "acme-corp" :patient-id "123"})
;; => GET /v1/acme-corp/Patient/123
```

## Unique Names Validation

The engine enforces that all operation names are unique across the entire configuration, including nested groups. If you define two operations with the same name (even in different groups), `initialize` will throw an error.

**This is invalid:**
```clojure
:operations [{:prefix "v1"
              :operations [{:name :get-patient :method :get}]}
             
             {:prefix "v2"
              :operations [{:name :get-patient :method :get}]}]
;; Error: Duplicate operation name :get-patient
```

## Complete Real-World Example

```clojure
:operations [
  ;; Public endpoint (no group needed)
  {:name        :get-metadata
   :method      :get
   :path        "metadata"
   :auth?       false}

  ;; Patient operations grouped under common prefix
  {:prefix ["v1" "Patient"]
   :operations [{:name        :search-patients
                 :method      :get
                 :request     {:query-params {"name" :ref?/name
                                              "birthdate" :ref?/birthdate}}}
                
                {:name        :read-patient
                 :method      :get
                 :path        [:ref/patient-id]}
                
                {:name        :create-patient
                 :method      :post
                 :request     {:content-type :json
                               :body :ref/patient-data}}
                
                {:name        :update-patient
                 :method      :put
                 :path        [:ref/patient-id]
                 :request     {:content-type :json
                               :body :ref/patient-data}}
                
                {:name        :delete-patient
                 :method      :delete
                 :path        [:ref/patient-id]}]}

  ;; Observation operations with nested grouping
  {:prefix "v1"
   :operations [{:prefix "Observation"
                 :operations [{:name   :search-observations
                               :method :get
                               :request {:query-params {"patient" :ref/patient-id
                                                        "code" :ref?/code}}}
                              
                              {:name   :read-observation
                               :method :get
                               :path   [:ref/observation-id]}]}]}]
```

## When to Use OperationGroups

**Use OperationGroups when:**
- Multiple operations share the same path prefix (2+ operations)
- You want to organize operations by resource type (Patient, Observation, etc.)
- You need to change a prefix in one place instead of updating many operations

**Don't use OperationGroups when:**
- You only have one operation with a given prefix
- Operations have completely different paths with no common structure
- The grouping adds complexity without reducing duplication

## Important Notes

1. **Groups are flattened at compile time** — The engine converts all groups into a flat list of operations before compiling them. There's no runtime overhead from using groups.

2. **All operation fields work inside groups** — Operations inside groups support all the same fields as standalone operations: `:auth?`, `:request`, `:transformers`, `:description`, etc.

3. **Prefix can be a string or vector** — Just like operation paths, prefixes can be `"v1/Patient"` (string) or `["v1" "Patient"]` (vector). Both are valid.

4. **Empty groups are not allowed** — The `:operations` vector must contain at least one element. Validation will fail if you define an empty group.