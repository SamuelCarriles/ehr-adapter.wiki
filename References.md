Imagine you're building an adapter for a healthcare system. You need to make requests to endpoints like `/patients/12345/records`, where `12345` changes depending on the patient. You could hardcode values, but that would make your adapter rigid and useless for other contexts.

**References** are the solution: special keywords that act as intelligent placeholders. Instead of fixed values, you declare *what* you need, and the system handles injecting the correct value at the right moment.

```clojure
;; Instead of this:
{:path ["patients" "12345" "records"]}

;; You declare this:
{:path ["patients" :ref/patient-id "records"]}
```

### Anatomy of a reference

Every reference follows the pattern `:ref[?][#type]/name`, where each part has a specific purpose:

| Component | Meaning | Example |
|-----------|---------|---------|
| `ref` | Mandatory namespace | `:ref/...` |
| `?` | Optional (if present) | `:ref?/...` |
| `#type` | Type validation (if present) | `:ref#pos-int/...` |
| `name` | The referent (what data you need) | `:ref/patient-id` |

**Examples in action:**

```clojure
:ref/patient-id           ;; "I need the patient ID, no restrictions"
:ref?/status              ;; "If you have a status, use it; if not, no problem"
:ref#pos-int/age          ;; "I need an age, and it must be a positive integer"
:ref?#uuid/request-id     ;; "If you have a request ID, it must be a valid UUID"
```

### The journey of a reference

When you initialize an adapter, each reference goes through a three-stage pipeline. Understanding this flow is key to mastering the system:

#### 1. Coherence validation (`check`)

Before resolving anything, the system verifies that your configuration has no contradictions. It's like a compiler that catches errors before execution:

```clojure
;; CONTRADICTION: Is patient-id required or optional?
{:path [:ref/patient-id]
 :query {:id :ref?/patient-id}}

;; CONTRADICTION: Is record-id a string or an integer?
{:path [:ref#string/record-id]
 :body {:id :ref#pos-int/record-id}}

;; COHERENT: Each referent has a unique definition
{:path [:ref#string/patient-id]
 :query {:status :ref?/status}}
```

**Important**: `check` doesn't resolve values or validate types. It only guarantees that you don't declare the same referent in contradictory ways across different parts of your configuration.

#### 2. Partial resolution (`partial-resolve`)

With the initial context available, the system resolves what it can and leaves intact what doesn't have a value yet. This is crucial for configurations that are completed in stages:

```clojure
(def ctx {:base-url "https://api.clinic.com"})

;; :base-url is resolved, :ref/patient-id is left intact
(partial-resolve ctx {:url :ref/base-url :path [:ref/patient-id]})
;; => {:url "https://api.clinic.com" :path [:ref/patient-id]}
```

#### 3. Complete resolution (`resolve`)

When executing an operation, all references must be resolved. This is where the system is strict with required references and permissive with optional ones:

```clojure
;; All required references are present
(resolve {:patient-id "123" :status "active"}
         {:path [:ref/patient-id] :query {:status :ref?/status}})
;; => {:path ["123"] :query {:status "active"}}

;; A required reference is missing
(resolve {:status "active"}
         {:path [:ref/patient-id]})
;; => Throws: "The reference :ref/patient-id can't be resolved"

;; Optional references can be missing
(resolve {}
         {:query {:status :ref?/status}})
;; => {:query {:status nil}}
```

### Required vs optional: two philosophies

#### Required references (`:ref/`)

They are **strict contracts**. You declare: "This value MUST be available, no exceptions". If it's missing, the system fails fast with a clear error.

**When to use them:**
- Resource IDs that always exist
- Mandatory base URLs
- Authentication credentials
- Any data without which the operation makes no sense

```clojure
;; Without patient-id, there's no way to get the patient
{:path ["patients" :ref/patient-id]
 :method :get}
```

#### Optional references (`:ref?/`)

They are **friendly suggestions**. You declare: "If this value is available, use it; if not, continue without it". The system respects them but doesn't demand them.

**When to use them:**
- Optional filter parameters
- Custom headers
- Configurations with default values
- Data that may or may not be present depending on context

```clojure
;; The filter is optional; if it doesn't exist, the query doesn't include it
{:query {:filter :ref?/filter-value}
 :method :get}
```

### Types: the validation layer

References can be **untyped** (accept any value) or **typed** (validate that the value matches a specific type).

#### Untyped references

They are flexible and permissive. They accept any value that's in the context:

```clojure
:ref/patient-id  ;; Accepts "123", 123, #uuid "...", etc.
```

**When to use them:**
- When the type is irrelevant to the logic
- When different contexts provide the same data in different formats
- In early development stages where flexibility is a priority

#### Typed references

They add a validation layer that guarantees values meet specific expectations. The system uses an extensible multimethod to validate types:

```clojure
:ref#pos-int/age      ;; Must be a positive integer (> 0)
:ref#uuid/patient-id  ;; Must be a valid UUID object
:ref#instant-str/ts   ;; Must be an ISO-8601 string
```

**When to use them:**
- When the type is critical for the operation (numeric IDs, dates, UUIDs)
- To catch errors early in the pipeline
- To implicitly document system expectations
- When different operations require the same data in specific formats

### Supported types

The system includes validation for the most common types:

**Primitives:**
- string - Text strings
- int - Small integers (fits in Java int, not BigInt)
- integer - Integers of any size (positive, negative, zero, including BigInt)
- pos-int - Positive integers (> 0)
- boolean - `true` or `false`
- keyword - Clojure keywords

**Identifiers:**
- uuid - `java.util.UUID` objects
- uuid-str - Strings with valid UUID format

**Dates and times:**
- date - `java.util.Date` objects
- instant - `java.time.Instant` objects
- instant-str - ISO-8601 strings (e.g., `"2024-01-01T00:00:00Z"`)
- local-date - `java.time.LocalDate` objects
- local-date-str - Date strings (e.g., `"2024-01-01"`)
- local-date-time - `java.time.LocalDateTime` objects
- local-date-time-str - Datetime strings (e.g., `"2024-01-01T12:30:45"`)

**Collections:**
- map - Clojure maps
- vector - Clojure vectors

**Others:**
- fn - Clojure function

### Extending the system with custom types

The type system is extensible via the `validate` multimethod. You can add domain-specific types while maintaining system coherence.

**How type matching works:** When the system encounters a typed reference like `:ref#email/contact-email`, it parses the namespace (`ref#email`), splits it by the `#` character, and converts the type portion (`email`) to a keyword. This keyword is then used to dispatch to the appropriate method in the `validate` multimethod. Therefore, when extending the system, you must use keywords as dispatch values.

```clojure
(ns my-adapter.custom-types
  (:require [ehr-adapter.reference.type :as ref-type]))

;; Validate email format
(defmethod ref-type/validate :email
  [ref-data]
  (ref-type/check ref-data #(re-matches #"^[^@\s]+@[^@\s]+\.[^@\s]+$" %)))

;; Validate medical age range
(defmethod ref-type/validate :medical-age
  [ref-data]
  (ref-type/check ref-data #(and (integer? %) (<= 0 % 150))))

;; Validate ICD-10 code
(defmethod ref-type/validate :icd-10-code
  [ref-data]
  (ref-type/check ref-data #(re-matches #"^[A-Z]\d{2}(\.\d{1,2})?$" %)))

;; Usage in configuration
{:path ["patients" :ref#medical-age/age]
 :query {:diagnosis :ref?#icd-10-code/primary-diagnosis}
 :request {:headers {"X-Contact-Email" :ref#email/contact-email}}}
```

**Golden rule**: Always use `ref-type/check` when implementing new types. This function:
- Generates error messages consistent with the rest of the system
- Maintains behavioral uniformity

### System tools

The `ehr-adapter.reference.core` namespace exposes functions for working with references:

| Function | Purpose |
|----------|---------|
| `reference?` | Verifies if a keyword is a valid reference |
| `parse` | Extracts `:kind`, `:type`, and `:referent` from a reference |
| `resolve` | Resolves all references strictly |
| `partial-resolve` | Resolves what's possible, leaves the rest intact |
| `extract` | Extracts all references from a structure |
| `check` | Validates coherence (no contradictions) |

### Complete example: from configuration to execution

```clojure
;; 1. Configuration with typed and untyped references
(def config
  {:domain :my/clinic
   :base-url :ref#string/base-url
   :network {:request-handler my-handler}
   :operations
   [{:name :get-patient
     :path ["patients" :ref#pos-int/patient-id]
     :method :get
     :query {:include :ref?#string/include}
     :request {:headers {"X-Request-ID" :ref#uuid/request-id}}}
    {:name :search-patients
     :path ["patients"]
     :method :get
     :query {:name :ref?/search-name
             :age :ref?#medical-age/min-age}}]})

;; 2. Initial context (some values available, others not)
(def init-ctx
  {:base-url "https://api.clinic.com"
   :request-id (java.util.UUID/randomUUID)})

;; 3. Initialization: check → partial-resolve → schema validation
(def instance (initialize init-ctx config))

;; 4. Execution: missing references are resolved
(invoke instance :get-patient 
        {:patient-id 12345
         :include "allergies,medications"})
;; => GET https://api.clinic.com/patients/12345?include=allergies,medications
;;    Headers: X-Request-ID: <uuid>

(invoke instance :search-patients
        {:search-name "John"
         :min-age 18})
;; => GET https://api.clinic.com/patients?name=John&age=18
```

### Common errors and how to avoid them

**Schema contradictions:**
```clojure
;; Error: :patient-id appears as required and optional
{:path [:ref/patient-id]
 :query {:id :ref?/patient-id}}
;; Solution: Use a single consistent definition
```

**Incompatible types:**
```clojure
;; Error: :ref#pos-int/age receives a string
(resolve {:age "twenty"} {:path [:ref#pos-int/age]})
;; Solution: Ensure the context provides the correct type
(resolve {:age 20} {:path [:ref#pos-int/age]})
```

**Missing required references:**
```clojure
;; Error: :patient-id is required but not in the context
(resolve {} {:path [:ref/patient-id]})
;; Solution: Provide all required values or use optionals
(resolve {} {:path [:ref?/patient-id]})  ;; => {:path [nil]}
```

### Design philosophy

The reference system follows three principles:

1. **Fail fast**: Errors are detected as early as possible (coherence in `check`, types in `validate`, presence in `resolve`)
2. **Explicit over implicit**: Each reference clearly declares its expectations (required/optional, specific type)
3. **Controlled extensibility**: You can add custom types, but you must follow system patterns (`check`) to maintain coherence

This balance between flexibility and rigor allows you to build robust adapters that adapt to different contexts without sacrificing type safety.