## What is this library for?

If you're integrating with an Electronic Health Record (EHR) system (Epic, eClinicalWorks, Cerner, etc.), you typically need to: authenticate (often via multi-step OAuth2 or SMART on FHIR flows), call FHIR or proprietary REST endpoints, handle token expiration and refresh, and retry on flaky networks.

`ehr-adapter` lets you describe **all of that as a single Clojure map** — no classes, no imperative setup code, no hidden state. You hand this map to `ehr-adapter.core/initialize`, and it gives you back a ready-to-use **adapter instance** you call with `ehr-adapter.core/invoke`.

This guide explains the root structure of that configuration map. For detailed information on each section, see the dedicated pages linked at the bottom.

## The Root Configuration Map

The root configuration is validated against a strict schema (via [Malli](https://github.com/metosin/malli)) — if you misspell a key or provide the wrong type, `initialize` will throw immediately with a detailed, humanized error instead of failing later during a real HTTP call.

### Fields Matrix

| Key           | Type                | Required | Description                                                                                                                                           | Documentation                              |
|---------------|---------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `:domain`     | `Qualified Keyword` | **Yes**  | A unique, namespaced keyword identifying this adapter instance (e.g. `:eclinicalworks/tenant-beta`).                                                 | —                                          |
| `:base-url`   | `String`            | **Yes**  | The root web address of the EHR API. **No trailing slash.**                                                                                          | —                                          |
| `:network`    | `Map`               | **Yes**  | Contains your HTTP client function, middlewares, and retry/resiliency settings.                                                                      | [Network Configuration](https://github.com/SamuelCarriles/ehr-adapter/wiki/Network-Configuration)               |
| `:auth`       | `Map`               | No       | Authentication configuration with `:initial` (login sequence) and optional `:refresh` (token renewal).                                               | [Authentication Strategies](https://github.com/SamuelCarriles/ehr-adapter/wiki/Authentication-Strategies)           |
| `:operations` | `Vector`            | No       | List of endpoint templates or operation groups that the engine compiles into callable functions.                                                     |  [Endpoint Operations](https://github.com/SamuelCarriles/ehr-adapter/wiki/Endpoint-Operations)|

### Important things to know upfront

- **Nothing happens over the network until you call `initialize`.** That's when the initial auth layers actually run (if you configured `:auth`), so make sure your credentials are correct before that point.
- **`initialize` returns a plain Clojure map** (the "adapter instance"), not an opaque object. You just keep a reference to it and pass it to `invoke`.
- The whole engine is "data-driven": it's almost always just a Clojure map being walked over to resolve `:ref/...` placeholders, validated by Malli schemas, and dispatched via multimethods.

## Minimal Working Example

Here's the simplest possible configuration that actually works — no authentication, no transformers, just a basic GET request:

```clojure
(require '[babashka.http-client :as http]
         '[ehr-adapter.middleware.bb-http-client :as bb-http-client]
         '[ehr-adapter.core :as ehr])

(def minimal-config
  {:domain    :test/public-api
   :base-url  "https://api.example.com/v1"
   :network   {:request-handler http/request
               :middlewares     [bb-http-client/wrap]}
   :operations [{:name   :get-status
                 :method :get
                 :path   "status"}]})

(def adapter (ehr/initialize minimal-config))

;; Call the operation
(ehr/invoke adapter :get-status)
;; => {:status 200 :body {...}}
```

This configuration:
- Uses Babashka's HTTP client as the underlying transport
- Has no authentication (fine for public endpoints)
- Defines a single operation that GETs `/status`

## Key Concepts

### Dynamic References: `:ref/...` and `:ref?/...`

You can use `:ref/your-key` anywhere in the configuration as a placeholder for a value supplied at runtime:

- **`:ref/your-key`** — **required**. If missing when you call `invoke`, the engine throws before sending anything.
- **`:ref?/your-key`** — **optional**. If missing, it's simply dropped from the request.

```clojure
{:name   :get-patient
 :method :get
 :path   ["Patient" :ref/patient-id]}

;; Calling it:
(ehr/invoke adapter :get-patient {:patient-id "12345"})
;; => GET https://api.example.com/v1/Patient/12345
```

### Partial Resolution with `ctx`

`initialize` accepts an optional `ctx` map that provides values for `:ref/...` placeholders in the configuration itself (not just at runtime). This lets you create **templates** that work across environments:

```clojure
(def template
  {:domain    :ref/domain
   :base-url  :ref/base-url
   :network   {:request-handler http/request
               :middlewares     [bb-http-client/wrap]}
   :auth      {:initial [{:type          :oauth2
                          :client-id     :ref/client-id
                          :client-secret :ref/client-secret
                          ;; ...
                          }]}})

(def sandbox-ctx
  {:domain       :ehr/sandbox
   :base-url     "https://sandbox.api.example.com"
   :client-id    "sandbox-client-123"
   :client-secret "sandbox-secret-xyz"})

(def adapter (ehr/initialize sandbox-ctx template))
```

The same template can be reused with different `ctx` maps for different environments (`:sandbox`, `:prod`, etc.) without changing the template itself.

## Next Steps

For detailed information on each configuration section, see:

- **[Authentication Strategies](https://github.com/SamuelCarriles/ehr-adapter/wiki/Authentication-Strategies)** — How to configure OAuth2, SMART on FHIR, Basic Auth, and custom authentication flows
- **[Network Configuration](https://github.com/SamuelCarriles/ehr-adapter/wiki/Network-Configuration)** — HTTP client setup, middlewares, retries, and error handling
- **[Endpoint Operations](https://github.com/SamuelCarriles/ehr-adapter/wiki/Endpoint-Operations)** — Defining operations, using `:ref/...` in paths and requests, overriding at call time
- **[OperationGroups](https://github.com/SamuelCarriles/ehr-adapter/wiki/Operation-Groups)** — Grouping operations with shared path prefixes to reduce duplication
- **[IO Transformers](https://github.com/SamuelCarriles/ehr-adapter/wiki/IO-Transformers)** — Transforming input/output data at the operation level