Operations often need to adapt data before sending it to the EHR or transform the response before returning it to your application. IO Transformers let you define this logic declaratively at the operation level, keeping your business code clean and focused.

## What Are Transformers?

Transformers are optional functions that run before and after an operation executes:

- **`:in` transformers** — Modify the **context** before the operation runs. The transformed context is then used to resolve `:ref/...` placeholders in the request.
- **`:out` transformers** — Modify the **response** after the operation completes, before it's returned to the caller.

Each transformer is a simple Clojure function that takes one argument and returns a value:

- `:in` functions receive the context map and return a (possibly modified) context map
- `:out` functions receive the response map and return a (possibly modified) response map

## Structure

Add a `:transformers` map to any operation:

```clojure
{:name        :create-patient
 :method      :post
 :path        "Patient"
 :request     {:body :ref/patient-data}
 :transformers {:in  [normalize-patient-data add-timestamps]
                :out [extract-resource-id format-response]}}
```

| Key    | Required? | Description                                                                                                                                           |
|--------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:in`  | No        | Vector of functions applied to the context before execution. Each function receives the context and returns a context.                                |
| `:out` | No        | Vector of functions applied to the response after execution. Each function receives the response and returns a response.                              |

Both `:in` and `:out` are optional. You can use one, both, or neither.

## How `:in` Transformers Work

`:in` transformers modify the context **before** the engine resolves `:ref/...` placeholders in the request. This means you can inject computed values, normalize data structures, or add metadata that the request template can reference.

**Example — Injecting computed values:**
```clojure
(defn add-request-id [ctx]
  (assoc ctx :request-id (str "req-" (random-uuid))))

(defn normalize-patient [ctx]
  (if-let [patient (:patient-data ctx)]
    (assoc ctx :patient-data (-> patient
                                 (update :name str/trim)
                                 (update :birthDate format-date)))
    ctx))

{:name        :create-patient
 :method      :post
 :path        "Patient"
 :request     {:body :ref/patient-data
               :headers {"X-Request-Id" :ref/request-id}}
 :transformers {:in [normalize-patient add-request-id]}}
```

**Execution flow:**
1. Context arrives: `{:patient-data {:name "  John Doe  " :birthDate "1990-01-01"}}`
2. `normalize-patient` runs → trims name, formats date
3. `add-request-id` runs → adds `:request-id "req-abc-123"`
4. Engine resolves `:ref/patient-data` and `:ref/request-id` from the transformed context
5. HTTP request is sent with normalized data and custom header

## How `:out` Transformers Work

`:out` transformers modify the response **after** the HTTP call completes but **before** it's returned to the caller. This is useful for extracting specific fields, reformatting the response, or adding metadata.

**Example — Extracting and reformatting:**
```clojure
(defn extract-resource [response]
  (assoc response :resource (get-in response [:body :resource])))

(defn add-metadata [response]
  (assoc response :metadata {:fetched-at (System/currentTimeMillis)
                             :source "ehr-adapter"}))

{:name        :read-patient
 :method      :get
 :path        ["Patient" :ref/patient-id]
 :transformers {:out [extract-resource add-metadata]}}
```

**Execution flow:**
1. HTTP response arrives: `{:status 200 :body {:resourceType "Patient" :id "123" :name [...]}}`
2. `extract-resource` runs → adds `:resource` key with the Patient resource
3. `add-metadata` runs → adds `:metadata` with timestamp and source
4. Final response returned to caller includes original fields plus extracted/metadata fields

## Chaining Multiple Transformers

Transformers are applied **left-to-right** using `reduce`. The output of each transformer becomes the input to the next:

```clojure
:transformers {:in  [step-1 step-2 step-3]
               :out [step-a step-b]}

;; Equivalent to:
;; :in  → (step-3 (step-2 (step-1 ctx)))
;; :out → (step-b (step-a response))
```

**Example — Data pipeline:**
```clojure
(defn validate-input [ctx]
  (when-not (:patient-data ctx)
    (throw (ex-info "Missing patient data" {})))
  ctx)

(defn enrich-with-defaults [ctx]
  (update ctx :patient-data
          #(merge {:active true :gender "unknown"} %)))

(defn log-transformation [ctx]
  (println "Transforming patient:" (get-in ctx [:patient-data :name]))
  ctx)

{:name        :create-patient
 :method      :post
 :path        "Patient"
 :request     {:body :ref/patient-data}
 :transformers {:in [validate-input enrich-with-defaults log-transformation]}}
```

## Common Use Cases

### 1. Normalizing Input Data
Clean up or standardize data before sending to the EHR:
```clojure
(defn normalize-phone [ctx]
  (if-let [phone (get-in ctx [:patient-data :telecom 0 :value])]
    (assoc-in ctx [:patient-data :telecom 0 :value]
              (str/replace phone #"[^\d+]" ""))
    ctx))
```

### 2. Adding Audit Metadata
Inject tracking information into requests:
```clojure
(defn add-audit-trail [ctx]
  (assoc ctx :audit-info {:user-id (:current-user ctx)
                          :timestamp (System/currentTimeMillis)
                          :source-system "ehr-adapter"}))
```

### 3. Extracting Specific Response Fields
Simplify the response for your application:
```clojure
(defn extract-patient-id [response]
  (if (= 200 (:status response))
    (assoc response :patient-id (get-in response [:body :id]))
    response))
```

### 4. Error Response Transformation
Normalize error responses from different EHRs:
```clojure
(defn normalize-error [response]
  (if (>= (:status response) 400)
    (assoc response :error {:code (:status response)
                            :message (get-in response [:body :issue 0 :diagnostics])})
    response))
```

### 5. Pagination Handling
Transform paginated responses into a unified format:
```clojure
(defn flatten-pagination [response]
  (let [body (:body response)
        links (get-in body [:link :rel "next"])]
    (assoc response :pagination {:next-url links
                                 :total (get-in body [:total :value])})))
```

## Integration with References

`:in` transformers run **before** reference resolution, so you can use them to prepare values that `:ref/...` placeholders will consume:

```clojure
(defn compute-date-range [ctx]
  (let [start (:start-date ctx)
        end (or (:end-date ctx) (java.time.LocalDate/now))]
    (assoc ctx :date-range (str start ".." end))))

{:name        :search-observations
 :method      :get
 :path        "Observation"
 :request     {:query-params {"date" :ref/date-range
                              "patient" :ref/patient-id}}
 :transformers {:in [compute-date-range]}}

;; Calling it:
(ehr/invoke adapter :search-observations 
            {:patient-id "123" :start-date "2024-01-01"})
;; :in transformer computes :date-range "2024-01-01..2024-12-19"
;; Request becomes: GET /Observation?date=2024-01-01..2024-12-19&patient=123
```

## Serialization and Dynamic References

Transformers are functions, so when you export a configuration using `ehr-adapter.io.core/export!`, they get replaced with `:ref/...` placeholders:

```clojure
;; Original config
{:name :create-patient
 :transformers {:in [my-ns/normalize-patient]}}

;; After export
{:name :create-patient
 :transformers {:in [:ref/operations.0.transformers.in.0]}}
```

When you import the configuration back, you must supply the actual functions via the `ctx` argument to `initialize`, just like with middlewares and auth handlers.

## Important Notes

1. **Transformers are optional** — If you don't need transformation, simply omit the `:transformers` key. The operation will work normally.

2. **`:in` and `:out` are independent** — You can use one without the other. An operation with only `:in` will transform the context but leave the response unchanged.

3. **Transformers don't affect auth** — The `:in` transformers run after authentication is resolved. They cannot modify auth tokens or headers added by the auth system.

4. **Exceptions in transformers halt execution** — If an `:in` transformer throws, the HTTP request is never made. If an `:out` transformer throws, the error propagates to the caller.

5. **Transformers work in OperationGroups** — You can define transformers on operations inside groups just like standalone operations.

6. **No access to the request in `:out`** — `:out` transformers only receive the response, not the original request. If you need request data in `:out`, capture it in `:in` and pass it through the context (though this is unusual).

## Complete Example

```clojure
(defn validate-patient [ctx]
  (when-not (get-in ctx [:patient-data :name])
    (throw (ex-info "Patient name is required" {})))
  ctx)

(defn add-defaults [ctx]
  (update ctx :patient-data
          #(merge {:active true
                   :gender "unknown"
                   :meta {:lastUpdated (java.time.Instant/now)}}
                  %)))

(defn extract-id [response]
  (if (= 201 (:status response))
    (assoc response :patient-id (get-in response [:body :id]))
    response))

(defn log-creation [response]
  (when (:patient-id response)
    (println "Created patient:" (:patient-id response)))
  response)

:operations [{:name        :create-patient
              :method      :post
              :path        "Patient"
              :request     {:content-type :json
                            :body :ref/patient-data}
              :transformers {:in  [validate-patient add-defaults]
                             :out [extract-id log-creation]}
              :description "Create a new patient with validation and defaults"}]
```

This operation:
- Validates that the patient has a name (`:in`)
- Adds default values and metadata (`:in`)
- Extracts the new patient ID from the response (`:out`)
- Logs the creation (`:out`)