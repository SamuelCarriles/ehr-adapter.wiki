Adapter configurations often contain sensitive data (API keys, tokens, private keys) and environment-specific values. The `ehr-adapter.io.core` namespace provides functions to serialize configurations safely, replacing functions with references (`:ref/...`) that can be resolved later.

## Why Export/Import?

**Security**: Never commit secrets to version control. Export your config template, store it separately, and resolve sensitive values at runtime.

**Portability**: Share configuration templates across environments (dev, staging, prod) without duplicating the entire structure.

**Versioning**: Track configuration changes independently from code changes.

**Collaboration**: Share config templates with team members who need to supply their own credentials.

## The Serialization Process

When you export a configuration, the engine walks through the entire structure and replaces every function with a `:ref/...` keyword that indicates its location:

**Before export:**
```clojure
{:network {:request-handler babashka.http-client/request
           :middlewares [bb-http-client/wrap jsonista/wrap]}
 :auth {:initial [{:type :custom
                   :handler my-auth-handler}]}}
```

**After export:**
```clojure
{:network {:request-handler :ref#fn/network.request-handler
           :middlewares [:ref#fn/network.middlewares.0 
                        :ref#fn/network.middlewares.1]}
 :auth {:initial [{:type :custom
                   :handler :ref#fn/auth.initial.0.handler}]}}
```

The `:ref#fn/...` keywords tell you exactly where each function was in the original structure, making it easy to supply them back when importing.

## Exporting Configurations

### `export!` Function

```clojure
(export! config opts)
```

**Parameters:**
- `config` - The adapter configuration map (must pass schema validation)
- `opts` - Options map with:
  - `:format` - `:edn` or `:transit` (required)
  - `:dir` - Directory path (optional)
  - `:file-name` - File name (optional)

**Behavior:**
- If `:dir` and/or `:file-name` provided → writes to disk, returns `java.io.File`
- If neither provided → returns serialized string in memory

### Examples

**Export to EDN string (in-memory):**
```clojure
(require '[ehr-adapter.io.core :as io])

(def config
  {:domain :test/clinic
   :base-url "https://api.example.com"
   :network {:request-handler babashka.http-client/request
             :middlewares [bb-http-client/wrap]}
   :auth {:initial [{:type :oauth2
                     :client-id "my-client"
                     :client-secret "secret"}]}})

(def edn-string (io/export! config {:format :edn}))
;; => "{:domain :test/clinic, :base-url \"https://api.example.com\", ...}"
```

**Export to Transit string (in-memory):**
```clojure
(def transit-string (io/export! config {:format :transit}))
;; => "[\"^ \",\"~:domain\",\"~:test/clinic\",...]"
```

**Export to file with auto-generated name:**
```clojure
(def file (io/export! config {:format :edn :dir "configs"}))
;; => #object[java.io.File ...]
;; Creates: configs/test.clinic-20241219-143022.edn
```

**Export to file with custom name:**
```clojure
(def file (io/export! config {:format :edn 
                              :dir "configs" 
                              :file-name "my-adapter.edn"}))
;; Creates: configs/my-adapter.edn
```

**Export to current directory:**
```clojure
(def file (io/export! config {:format :edn 
                              :file-name "adapter-config.edn"}))
;; Creates: ./adapter-config.edn
```

### File Naming Convention

When you don't provide `:file-name`, the engine generates one using:
- Domain namespace and name (e.g., `test.clinic`)
- Timestamp in `yyyyMMdd-HHmmss` format
- Format extension (`.edn` or `.json` for transit)

Example: `test.clinic-20241219-143022.edn`

## Importing Configurations

### `import` Function

```clojure
(import opts)
```

**Parameters:**
- `opts` - Options map with:
  - `:format` - `:edn` or `:transit` (required)
  - `:file` - `java.io.File` object (optional)
  - `:dir` - Directory path (optional)
  - `:file-name` - File name (optional)

**File Resolution:**
- If `:file` provided → uses that file directly
- If `:dir` and `:file-name` provided → joins them
- If only `:file-name` provided → looks in current directory
- Throws `:missing/file` if file doesn't exist

### Examples

**Import from file object:**
```clojure
(require '[clojure.java.io :as jio])

(def file (jio/file "configs/my-adapter.edn"))
(def imported (io/import {:format :edn :file file}))
;; => {:domain :test/clinic
;;     :base-url "https://api.example.com"
;;     :network {:request-handler :ref#fn/network.request-handler
;;               :middlewares [:ref#fn/network.middlewares.0]}
;;     ...}
```

**Import from directory + file name:**
```clojure
(def imported (io/import {:format :edn 
                          :dir "configs" 
                          :file-name "my-adapter.edn"}))
```

**Import from current directory:**
```clojure
(def imported (io/import {:format :edn 
                          :file-name "adapter-config.edn"}))
```

**Import Transit format:**
```clojure
(def imported (io/import {:format :transit 
                          :file-name "adapter-config.json"}))
```

## Complete Workflow: Export → Modify → Import → Initialize

### Step 1: Export your template

```clojure
(def template-config
  {:domain :ehr/production
   :base-url :ref/base-url
   :network {:request-handler :ref#fn/request-handler
             :middlewares [:ref#fn/middleware-0 :ref#fn/middleware-1]}
   :auth {:initial [{:type :smart-on-fhir/backend-services
                     :client-id :ref/client-id
                     :private-key :ref/private-key
                     :key-id :ref/key-id
                     :algorithm :rs384
                     :audience :ref/audience
                     :scopes :ref/scopes
                     :token-url :ref/token-url}]}
   :operations [{:name :get-patient
                 :method :get
                 :path ["Patient" :ref/patient-id]}]})

;; Export to file
(io/export! template-config 
            {:format :edn 
             :dir "configs" 
             :file-name "ehr-template.edn"})
```

### Step 2: Store secrets separately

Keep your secrets in a secure location (environment variables, secret manager, encrypted file):

```clojure
;; secrets.edn (NOT in version control)
{:base-url "https://fhir.production.com"
 :client-id "prod-client-abc123"
 :private-key "-----BEGIN PRIVATE KEY-----\n..."
 :key-id "prod-key-2024"
 :audience "https://fhir.production.com/oauth/token"
 :scopes ["system/Patient.read" "system/Observation.read"]
 :token-url "https://fhir.production.com/oauth/token"}
```

### Step 3: Import and resolve at runtime

```clojure
(require '[ehr-adapter.core :as ehr]
         '[ehr-adapter.io.core :as io]
         '[babashka.http-client :as http]
         '[ehr-adapter.middleware.bb-http-client :as bb-http-client]
         '[ehr-adapter.middleware.jsonista :as jsonista])

;; Import the template
(def serialized-config (io/import {:format :edn 
                                   :dir "configs" 
                                   :file-name "ehr-template.edn"}))

;; Load secrets from secure source
(def secrets (load-secrets-from-secure-storage))

;; Build context with all :ref values
(def ctx (merge secrets
                {:request-handler http/request
                 :middleware-0 bb-http-client/wrap
                 :middleware-1 jsonista/wrap}))

;; Initialize with resolved config
(def adapter (ehr/initialize ctx serialized-config))

;; Use the adapter
(ehr/invoke adapter :get-patient {:patient-id "12345"})
```

## Format Comparison

| Format   | Extension | Use Case                                      | Human Readable |
|----------|-----------|-----------------------------------------------|----------------|
| `:edn`   | `.edn`    | Debugging, manual editing, version control    | Yes            |
| `:transit`| `.json`  | Performance, large configs, machine-to-machine| No             |

**Recommendation:** Use `:edn` for development and debugging, `:transit` for production deployments.

## Important Notes

1. **Validation happens on export** - The config must pass schema validation before it can be exported. If validation fails, `export!` throws an error.

2. **Functions are replaced, not serialized** - The export process doesn't try to serialize functions (which is impossible). It replaces them with `:ref` placeholders that you must supply when importing.

3. **All functions are replaced** - This includes `:request-handler`, all `:middlewares`, auth `:handler` functions, and operation `:transformers`.

4. **Refs are indexed** - When you have multiple functions in a vector (like middlewares), each gets an indexed ref: `:ref/network.middlewares.0`, `:ref/network.middlewares.1`, etc.

5. **Import doesn't validate** - The `import` function just reads the file. Validation happens when you call `initialize` with the imported config.

6. **Missing refs fail fast** - If your `ctx` doesn't provide a value for a `:ref` placeholder, `initialize` will throw a clear error showing which refs are missing.

## Error Handling

**Export errors:**
```clojure
;; Invalid config
(io/export! {:invalid "config"} {:format :edn})
;; => Throws :invalid/schema with detailed validation errors
```

**Import errors:**
```clojure
;; File doesn't exist
(io/import {:format :edn :file-name "nonexistent.edn"})
;; => Throws :missing/file

;; Invalid format
(io/import {:format :yaml :file-name "config.edn"})
;; => Throws :invalid/format
```

## Integration with Configuration Libraries

### With Aero

```clojure
(require '[aero.core :as aero])

;; config.edn
{:adapters #profile {:dev {:ehr {:base-url "https://dev.api.com"
                                 :client-id "dev-client"}}
                     :prod {:ehr {:base-url #env EHR_BASE_URL
                                  :client-id #env EHR_CLIENT_ID}}}}

;; Load profile-specific config
(def env-config (aero/read-config "config.edn" {:profile :prod}))
(def secrets (get-in env-config [:adapters :ehr]))

;; Import template and merge with secrets
(def template (io/import {:format :edn :file-name "template.edn"}))
(def adapter (ehr/initialize secrets template))
```

### With Environment Variables

```clojure
(def ctx {:base-url (System/getenv "EHR_BASE_URL")
          :client-id (System/getenv "EHR_CLIENT_ID")
          :private-key (slurp (System/getenv "EHR_PRIVATE_KEY_PATH"))
          :request-handler http/request
          :middleware bb-http-client/wrap})

(def template (io/import {:format :edn :file-name "template.edn"}))
(def adapter (ehr/initialize ctx template))
```

## Best Practices

1. **Export once, import many times** - Create your template once and reuse it across environments.

2. **Keep templates in version control** - The exported template (with `:ref` placeholders) is safe to commit.

3. **Never commit resolved configs** - Once you've merged secrets, don't save that config anywhere.

4. **Use descriptive ref names** - Instead of `:ref/fn-0`, use meaningful names like `:ref/request-handler` to make your template self-documenting.

5. **Validate after import** - Always call `initialize` after importing to catch missing refs early.

6. **Document required refs** - Keep a list of all `:ref` placeholders your template requires so users know what to provide.