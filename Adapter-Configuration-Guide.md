## What is this library for?

If you're integrating with an Electronic Health Record (EHR) system (Epic, eClinicalWorks, Cerner, etc.), you typically need to: authenticate (often via multi-step OAuth2 or SMART on FHIR flows), call FHIR or proprietary REST endpoints, handle token expiration and refresh, and retry on flaky networks.

`ehr-adapter` lets you describe **all of that as a single Clojure map** — no classes, no imperative setup code, no hidden state. You hand this map to `ehr-adapter.core/initialize`, and it gives you back a ready-to-use **adapter instance** you call with `ehr-adapter.core/invoke`.

This guide explains every key you can put in that configuration map.

## The Root Configuration Map

The root configuration is validated against a strict schema (via [Malli](https://github.com/metosin/malli)) — if you misspell a key or provide the wrong type, `initialize` will throw immediately with a detailed, humanized error instead of failing later during a real HTTP call.

### Fields Matrix

| Key               | Type      | Required | Description                                                                                                                                                                  | Example                                                |
| ----------------- | --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `:domain`         | `Qualified Keyword` | **Yes**  | A unique, namespaced keyword identifying this specific clinic/tenant setup. Used internally for identification, not for routing logic. Must have a namespace (e.g. `:foo/bar`, not just `:bar`). | `:eclinicalworks/tenant-beta`                          |
| `:base-url`       | `String`  | **Yes**  | The root web address of the EHR API. **Rule:** no trailing slash `/`.                                                                                                                                     | `"https://api.interop-ehr.com/v2"`                     |
| `:middlewares`    | `Vector`  | **Yes**  | A list of functions that wrap your request handler, applied in order. **Must contain at least one element** — typically the function that adapts your real HTTP client's request/response shape to the engine's internal format (e.g. `ehr-adapter.middleware.bb-http-client/wrap` for Babashka's HTTP client), plus optionally a JSON (de)serialization middleware like `ehr-adapter.middleware.jsonista/wrap`. | `[bb-http-client/wrap jsonista/wrap]`                  |
| `:network-config` | `Map`     | **Yes**  | Where your actual HTTP client function lives, plus retry/resiliency settings.                                                                                                                              | _(See [Network Configuration](#2-network-configuration-network-config))_ |
| `:auth`           | `Map`     | No       | Contains `:initial` (the login sequence run once at startup) and optionally `:refresh` (a separate sequence used later to renew an expired token). If omitted, the adapter has no authentication at all (fine for public/test endpoints). | _(See [Authentication](#1-authentication-auth))_        |
| `:operations`     | `Vector`  | No       | A list of endpoint templates that the engine compiles into callable functions you trigger via `invoke`.                                                                                                   | _(See [Endpoint Operations](#3-endpoint-operations-operations))_ |

### Important things a newcomer should know upfront

- **Nothing happens over the network until you call `initialize`.** That's when the initial auth layers actually run (if you configured `:auth`), so make sure your credentials are correct before that point — errors will surface immediately.
- **`initialize` returns a plain Clojure map** (called the "adapter instance"), not some opaque object. You don't need to manage any class or stateful component lifecycle yourself, besides keeping a reference to that returned map.
- The whole engine is "data-driven": if something seems too magic, remember it's almost always just a Clojure map being walked over (`postwalk`) to resolve `:ref/...` placeholders, validated by Malli schemas, and dispatched via multimethods based on a `:type` key. There's no reflection, no annotations, no macros doing surprising things behind your back.

## 1. Authentication (`:auth`)

EHR systems rarely let you log in with a single call. Often you need a multi-step handshake: hit a perimeter gateway, then exchange credentials for a token, then maybe sign a JWT assertion. `:auth` models this as **two separate sequences**:

```clojure
:auth {:initial [...]   ;; required — runs once when `initialize` is called
       :refresh [...]}  ;; optional — runs later when the token needs renewal
```

- **`:initial`** `[Required]` A vector of authentication layer maps, executed in order. The result becomes the adapter's initial auth state.
- **`:refresh`** `[Optional]` A separate vector of layers used to renew the token later. **If you omit it, `:initial` is reused as the refresh sequence.** Only provide `:refresh` if renewing the token requires a genuinely different flow than the first login (e.g. using a `refresh_token` grant instead of `client_credentials`).

Each layer in either vector is a map with a `:type` key. The engine runs them top to bottom, **threading a single context map through all of them** — each layer can read what a previous layer produced.

### Dynamic Variables: `:ref/...` and `:bindings`

This is the mechanism that lets one layer's output feed into the next layer's input. It works in two steps:

**Step 1 — `:bindings` pulls data out of the running context into named slots.**

`:bindings` is a map where each key is the name you want to use locally, and each value is a path (suitable for `get-in`) into the context accumulated so far.

```clojure
{:bindings {:secret [:client :id]}}
```

This says: "look up `[:client :id]` in the context, and from now on, make that value available under the name `:secret`."

**Step 2 — `:ref/your-name` resolves to whatever was bound (or already existed) under that name.**

```clojure
{:type          :oauth2
 :bindings      {:secret [:client :secret]}
 :client-secret :ref/secret
 ...}
```

If the lookup fails — the path doesn't exist anywhere in the context — the engine **halts immediately** with a detailed exception (showing the unresolved reference, the full context, and your bindings map), rather than silently sending a malformed request.

> **Practical tip:** the context starts as whatever you pass as the optional `ctx` argument to `initialize` (empty map by default), and after each layer runs, that layer's result gets merged in. So a value produced by layer 1 (e.g. an access token nested under `:body :access_token`) is visible to layer 2's `:bindings`.

### Auth Types & Field Contracts

#### Strategy `:basic-auth`

The simplest strategy. By itself it just base64-encodes credentials — it does **not** call any endpoint unless you explicitly tell it to.

- **`:type`** `[Required]` Must be `:basic-auth`.
- **`:username`** `[Required]` Non-blank string.
- **`:password`** `[Required]` Non-blank string.
- **`:options`** `[Optional]` A map with a `:request` key (see [HTTP Request Option shape](#http-request-option-shape) below). **If you omit `:options`, the layer just returns `{:token "<base64>", :token-type "Basic"}` as the auth state — useful when the EHR expects you to send this Basic header on every actual data request, rather than exchanging it for a separate bearer token.** If you provide `:options {:request {...}}`, the layer instead injects the `Authorization: Basic ...` header into that request and **executes it**, returning the EHR's raw response (e.g. when Basic Auth is just the first step to obtain a real token from a login endpoint).

```clojure
;; Variant A: just hold the encoded credentials, send on every request
{:type     :basic-auth
 :username "integrator_app"
 :password "SecurePassword987!"}

;; Variant B: exchange Basic Auth for a real token via a login endpoint
{:type     :basic-auth
 :username "integrator_app"
 :password "SecurePassword987!"
 :options  {:request {:method :post
                       :url    "https://auth.interop-ehr.com/v2/login"}}}
```

#### Strategy `:oauth2`

The standard OAuth2 Client Credentials flow. Unlike `:basic-auth`, this **always** performs an HTTP request to `:token-url`.

- **`:type`** `[Required]` Must be `:oauth2`.
- **`:token-url`** `[Required]` No trailing slash.
- **`:grant-type`** `[Required]` Usually `"client_credentials"`.
- **`:client-id`** `[Required]`
- **`:client-secret`** `[Required]`
- **`:scopes`** `[Optional]` A Clojure vector of strings, e.g. `["system/Patient.read" "system/Group.read"]`. The engine joins them with spaces into a single `scope` form parameter automatically.
- **`:options`** `[Optional]` `{:request {...}}` — anything you put here (extra headers, extra `:form-params`, etc.) is merged into the generated request, letting you support vendors with slightly non-standard token endpoints without needing a custom handler.

```clojure
{:type          :oauth2
 :token-url     "https://auth.interop-ehr.com/v2/oauth2/token"
 :grant-type    "client_credentials"
 :client-id     "client_usr_prod_01x"
 :client-secret "super-secret-oauth-string-xyz"
 :scopes        ["system/Patient.read"]}
```

#### Strategy `:smart-on-fhir/backend-services`

The strict SMART on FHIR Backend Services flow (RFC 7523 / asymmetric JWT-bearer). Instead of a shared secret, you sign a short-lived JWT locally with a private key and exchange it for a token.

- **`:type`** `[Required]` Must be `:smart-on-fhir/backend-services`.
- **`:client-id`** `[Required]`
- **`:token-url`** `[Required]` No trailing slash. The endpoint the engine sends the signed JWT assertion to in order to obtain the access token.
- **`:audience`** `[Required]` No trailing slash. Used explicitly and only as the JWT's `aud` claim — there is no fallback or default. In practice this value is usually identical to `:token-url` (per the SMART on FHIR spec), but you must set it yourself; the engine does not infer it from `:token-url`.
- **`:scopes`** `[Required]` Vector of strings (space-joined automatically, same as `:oauth2`).
- **`:key-id`** `[Required]` Matches the JWT `kid` header — tells the auth server which public key to use to verify your signature.
- **`:algorithm`** `[Required]` **Must be a keyword, not a string**, and must be one of the algorithms supported by the underlying signing library (e.g. `:rs384`, `:es384`). A string like `"RS384"` will fail validation.
- **`:private-key`** `[Conditional]` Either a PEM-encoded string, **or** a single private JWK map. Provide this **or** `:private-key-set`, never both.
- **`:private-key-set`** `[Conditional]` A full JWKS map (`{:keys [...]}`) containing multiple JWKs. The engine picks the right one out of the set by matching `:key-id` against each key's `:kid`. Provide this **or** `:private-key`, never both.

```clojure
{:type             :smart-on-fhir/backend-services
 :client-id        "my-smart-app-id"
 :token-url        "https://fhir.epic.com/interconnect-fhiroauth/oauth2/token"
 :audience         "https://fhir.epic.com/interconnect-fhiroauth/oauth2/token"
 :scopes           ["system/Group.read" "system/Patient.read"]
 :key-id           "prod-key-v1"
 :algorithm        :rs384
 :private-key      "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"}
```

#### Strategy `:normalize`

A layer with no `:type`-specific HTTP call of its own. It exists purely to **reshape a previous layer's raw response into the standard token-state shape** the rest of the engine expects (`:token`, `:token-type`, `:expires-at`, `:refresh-token`), so that later code (header injection, token-expiry checks) works regardless of how each EHR vendor names its fields.

- **`:token`** `[Optional]` An extraction path, e.g. `[:body :access_token]`, pointing into the previous layer's result.
- **`:token-type`** `[Optional]` Extraction path, e.g. `[:body :token_type]`.
- **`:expires-in`** `[Optional]` Extraction path to a number of seconds; the engine converts this into an absolute `:expires-at` Unix timestamp for you.
- **`:refresh-token`** `[Optional]` Extraction path, if the EHR returns a refresh token.

```clojure
{:type        :normalize
 :token       [:body :access_token]
 :token-type  [:body :token_type]
 :expires-in  [:body :expires_in]}
```

> Put a `:normalize` layer right after whichever layer actually performs the token request (`:oauth2`, `:smart-on-fhir/backend-services`, or a `:basic-auth` exchanging for a real token), so the final auth state always has a consistent `:token`/`:token-type`/`:expires-at` shape.

#### Strategy `:custom`

An escape hatch for vendors that do something fully proprietary, or for steps that don't fit any built-in strategy.

- **`:type`** `[Required]` Must be `:custom`.
- **`:handler`** `[Required]` A Clojure function. It will be called as `(handler options request-handler)` — note it receives your `:options` map directly (not the whole layer), plus the wrapped network request function, and must return the (possibly updated) context contribution.
- **`:options`** `[Required in practice]` Whatever map your handler needs — entirely up to you, the schema only checks `:handler` is a function.

```clojure
{:type    :custom
 :handler my-app.auth/restructure-vendor-payload
 :options {:target-node [:response :auth_context :token]}}
```

### HTTP Request Option shape

Several strategies accept `:options {:request {...}}` to merge into (or trigger) an underlying HTTP call. That inner request map can contain: `:method`, `:url`, `:headers`, `:body`, `:form-params`, `:query-params`, `:timeout-ms`, `:content-type`, `:accept`. If you specify `:method` you must also specify `:url`, and vice versa — partial overrides of just headers/body without triggering a request are fine for `:basic-auth`'s "no exchange" mode, but anything that needs to actually fire a request needs both.

### A complete two-layer example

```clojure
:auth {:initial [{:type          :oauth2
                  :token-url     "https://auth.interop-ehr.com/v2/oauth2/token"
                  :grant-type    "client_credentials"
                  :client-id     "client_usr_prod_01x"
                  :client-secret "super-secret-oauth-string-xyz"
                  :scopes        ["system/Patient.read"]}

                 {:type       :normalize
                  :token      [:body :access_token]
                  :token-type [:body :token_type]
                  :expires-in [:body :expires_in]}]}
```

This is a typical minimal setup: layer 1 fetches the token, layer 2 normalizes the response into the shape the engine needs internally to know when to refresh it.

## 2. Network Configuration (`:network-config`)

This is where you plug in your actual HTTP client and configure how the engine should behave when requests fail or are slow.

> **Co-dependency Rule:** if you set `:retries`, you **must** also set `:retry-delay-ms`. Configuring one without the other is an invalid state and `initialize` will reject the whole configuration map.

| Key                | Type       | Required? | Description                                                                                                                                                                                         | Example             |
| ------------------ | ---------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `:request-handler` | `Function` | **Yes**   | The actual function that performs the network call. This is the bridge to the real world — e.g. `babashka.http-client/request`, `clj-http.client/request`, or any function with a compatible signature. Everything else in `:network-config` (retries) and in `:middlewares` wraps around this function. | `babashka.http-client/request` |
| `:retries`          | `Integer`  | No        | How many extra attempts the engine makes if a request fails. Minimum `1`.                                                                                                                                                          | `3`                  |
| `:retry-delay-ms`   | `Integer`  | No        | Base wait time in milliseconds before the next retry. How this number is actually used depends on `:retry-strategy`.                                                                                                              | `200`                |
| `:retry-strategy`   | `Keyword`  | No        | `:linear` — wait exactly `:retry-delay-ms` before every retry. `:exponential` — double the wait each time (`delay * 2^(attempt-1)`). If omitted, the engine waits a flat `:retry-delay-ms` every time, same as `:linear`. | `:exponential`       |
| `:retry-on`         | `Vector`   | No        | A vector of specific HTTP status codes that should trigger a retry. **A network exception (timeout, connection refused, etc.) always triggers a retry regardless of this list** — `:retry-on` only controls retries based on the status code of a response that did come back. | `[500 502 503 504]`  |
| `:before-retry`     | `Function` | No        | An optional callback invoked right before sleeping and retrying. Called as `(before-retry response request attempt delay-ms)`. Useful for logging, metrics, or alerting on flaky integrations. If it throws, the error is logged but the retry still proceeds — it cannot block or cancel a retry. | `(fn [resp req attempt delay] (log/warn ...))` |

### Things a newcomer should know

- **There is no `:timeout-ms` setting at this level.** Timeouts are a property of the request itself (see the `:timeout-ms` field inside individual HTTP request maps, e.g. inside an operation's `:request` or an auth layer's `:options {:request {...}}`), or of whatever client library you plug in via `:request-handler`.
- **Token expiration is not handled here.** Token refresh is **proactive**: before every `invoke` call on an operation that requires auth, the engine checks if the current token is expired (or about to expire, with a built-in safety buffer) and refreshes it ahead of time, independently of network retries. If your EHR returns a `401` mid-flight for some other reason, that is **not** automatically retried unless you explicitly add `401` to `:retry-on`.
- If you don't set `:retries` at all, requests simply succeed or fail on the first attempt — no retry machinery runs, so there's no cost to leaving it unset.

### Example

```clojure
:network-config {:request-handler babashka.http-client/request
                 :retries          3
                 :retry-delay-ms   200
                 :retry-strategy   :exponential
                 :retry-on         [502 503 504]}
```

## 3. Endpoint Operations (`:operations`)

Operations are templates for the actual endpoints you want to call (fetch a Patient, trigger a `$export`, etc.). The engine compiles each one into a function, stored internally under its `:name`, and you trigger it later with `ehr-adapter.core/invoke`.

### Fields Matrix

| Key            | Type                  | Required? | Plain English Description & Live Behavior                                                                                                                                                                                  | Example                                   |
| -------------- | --------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `:name`        | `Keyword`              | **Yes**   | The unique key used to identify and trigger this operation via `invoke`.                                                                                                                                                | `:get-patient-by-id`                       |
| `:method`      | `Keyword`              | **Yes**   | The HTTP verb. Allowed: `:get`, `:post`, `:put`, `:patch`, `:delete`, `:head`, `:options`, `:trace`, `:connect`.                                                                                                          | `:get`                                     |
| `:path`        | `String` or `Vector`   | **Yes**   | Either a single path string, or a vector of segments joined with `/` at call time. Segments can be plain strings (hardcoded) or `:ref/...` keywords (filled in dynamically — see below). **No segment may start or end with `/`.** | `["Patient" :ref/patientId]`               |
| `:auth?`       | `Boolean`              | No        | Whether this operation requires a valid auth token before executing. **Defaults to `true`.** Set to `false` for public endpoints (e.g. a `/metadata` capability statement) so `invoke` skips the token check/refresh entirely for this call. | `false`                                    |
| `:request`     | `Map`                  | No        | Extra pieces of the HTTP request for this operation — `:headers`, `:body`, `:form-params`, `:query-params`, `:timeout-ms`, `:content-type`, `:accept`. (Same shape as the request maps used elsewhere, just without `:method`/`:url`, since those come from `:method`/`:path`.) Can contain `:ref/...` placeholders anywhere, at any depth. | `{:headers {"Prefer" "respond-async"}}`    |
| `:description` | `String`               | No        | Plain-text documentation for your team, explaining the endpoint's real-world purpose. Purely informational — not used by the engine at runtime.                                                                       | `"Initialize an $export FHIR operation."` |

### How `:ref/...` and `:ref?/...` work in operations

Just like in `:auth` layers, you can drop `:ref/your-key` anywhere inside `:path` or `:request` as a placeholder for a value supplied at call time.

- **`:ref/your-key`** — **required**. If you call `invoke` without providing it, the engine throws before sending anything over the network.
- **`:ref?/your-key`** — **optional**. If missing at call time, it's simply dropped (along with the key holding it), instead of throwing.

```clojure
{:name        :get-patient-by-id
 :method      :get
 :path        ["Patient" :ref/patientId]
 :description "Retrieve a patient by their unique identifier."}
```

```clojure
;; Calling it:
(ehr/invoke adapter :get-patient-by-id {:patientId "12345"})
```

The map you pass as the third argument to `invoke` is the **runtime context** — it's where `:ref/...` and `:ref?/...` placeholders get their values from, both in `:path` and inside `:request`.

### Overriding or extending the request at call time

Besides supplying `:ref/...` values, you can also pass a `:request` key inside the runtime context to deep-merge extra request data **on top of** what the operation already defines — useful for one-off overrides without needing a separate operation definition for every variant.

```clojure
(ehr/invoke adapter :get-patient-by-id
            {:patientId "12345"
             :request   {:headers {"X-Trace-Id" "abc-123"}}})
```

Both maps are merged recursively (nested maps merge key by key, not replace wholesale), and any key that ends up with a `nil` value anywhere in the final request is stripped out automatically before the request is sent — so it's safe to write conditional logic that sometimes produces `nil` for an optional field.

### Things a newcomer should know

- **`:auth?` only controls whether a token is attached and refreshed for this specific call** — it has no effect on whether `:auth` is configured at the adapter level. If the adapter has no `:auth` at all, every operation behaves as if `:auth? false`, regardless of what you set here.
- **The final URL is always validated** as a proper absolute URL before the request fires (built from `:base-url` + the resolved `:path`), so a misconfigured `:base-url` or a path segment containing illegal characters fails fast with a clear error, rather than silently sending a broken request.
- Two operations can share the same underlying endpoint with different `:method`/`:request` combos — there's no rule against, say, having both `:get-patient` and `:update-patient` point at the same `:path` template.
- If you're not sure which `:ref/...` keys an operation needs, you don't need a special helper for it — since the adapter instance is just a plain map, you can inspect it directly with `get-in`:

```clojure
(get-in adapter [:ehr-adapter/operations :get-patient-by-id])
;; => {:handler #function[...], :auth? true, :required-keys #{:patientId}, :description "..."}
```
### Example

```clojure
:operations [{:name        :get-metadata
              :method      :get
              :path        "metadata"
              :auth?       false
              :description "Retrieve the server's FHIR CapabilityStatement"}

             {:name        :$export
              :method      :get
              :path        ["Group" :ref/group-id "$export"]
              :request     {:headers {"Prefer" "respond-async"}}
              :description "Initialize a bulk data export for a given group."}]
```

## Complete Real-World Implementation

In practice, you rarely want to hardcode secrets (client IDs, JWKS, tokens) directly inside your adapter configuration map. The recommended pattern is to treat the configuration as a **template**: every sensitive or environment-specific value is a `:ref/...` placeholder, and you supply the real values through the optional `ctx` argument of `initialize`.

`initialize` performs a **partial resolution** pass over the whole config before validating it: any `:ref/...` found in the config is replaced if a matching key exists in `ctx` — values that match are substituted in place, values that don't are left untouched (and if something required is left unresolved, schema validation will fail with a clear error, since e.g. `:ref/domain` is not a valid `:qualified-keyword`).

This means the same template can be reused across environments (`:sandbox`, `:prod`, different tenants), and you just swap which `ctx` slice you feed it.

### The template

```clojure
(require '[babashka.http-client :as http]
         '[ehr-adapter.middleware.bb-http-client :as bb-http-client]
         '[ehr-adapter.middleware.jsonista :as jsonista])

(def eclinicalworks-tenant
  {:domain          :ref/domain
   :base-url        :ref/base-url
   :network-config  {:request-handler http/request}
   :middlewares     [bb-http-client/wrap jsonista/wrap]

   :auth {:initial [{:type             :smart-on-fhir/backend-services
                     :client-id        :ref/client-id
                     :private-key-set  :ref/jwks
                     :key-id           :ref/kid
                     :algorithm        :ref/alg
                     :audience         :ref/audience
                     :scopes           :ref/scopes
                     :token-url        :ref/audience}]}

   :operations [{:name        :create/document-reference
                 :method      :post
                 :path        "DocumentReference"
                 :request     {:body {:resourceType "DocumentReference"
                                      :status       "current"
                                      :type         :ref/doc-type
                                      :subject      {:reference :ref/patient-ref}
                                      :content      [{:attachment {:contentType :ref/content-type
                                                                   :data        :ref/encoded-data
                                                                   :title       :ref?/title}}]
                                      :context      :ref?/document-context}}}]})
```

Notice two things in the `:create/document-reference` operation:

- `:domain`, `:base-url`, `:auth`, `:middlewares` etc. use **required** refs (`:ref/...`) — these come from your environment config and must always be present, or `initialize` fails fast.
- Inside the `:request :body`, **`:title` and `:context` use optional refs (`:ref?/...`)** instead. This is the pattern to use for genuinely optional fields in a FHIR (or any REST) payload: if the caller doesn't supply `:title` or `:document-context` at `invoke` time, those keys are simply dropped from the final body instead of throwing — exactly matching how optional FHIR elements behave (omit the field rather than send a null or empty one).

### Supplying real values via `ctx` (using `aero`)

A common setup (shown here using [`aero`](https://github.com/juxt/aero)) keeps all environment-specific values — including secrets pulled from env vars or local files — in a separate config file, profiled by environment:

```clojure
{:adapters #profile {:sandbox {:eclinicalworks {:tenant-01 {:jwks         #json-file ".jwk-priv.json"
                                                            :base-url     "https://staging-fhir.ecwcloud.com/fhir/r4/FFBJCD"
                                                            :audience     "https://staging-oauthserver.ecwcloud.com/oauth/oauth2/token"
                                                            :client-id    "_g1ZUnH-zz5LfSVi8Qb-xu2xjTVJVNo6d62gTjcV0A8"
                                                            :kid          "Fd5l9-DGsmXYOHu95FMZT4qG2WoyuLtklsEexkvXdzk"
                                                            :alg          :rs384
                                                            :scopes       ["system/DocumentReference.create"
                                                                          "system/DocumentReference.read"
                                                                          "system/Patient.read"]}}}
                     :prod {:eclinicalworks {:tenant-01 {:jwks      #json-file ".jwk.json"
                                             :base-url  #env ECW_ISS
                                             :audience  #env ECW_AUD
                                             :client-id #env ECW_CLIENT_ID
                                             :scopes    ["system/DocumentReference.create"
                                                         "system/DocumentReference.read"
                                                         "system/Patient.read"]}}}}}}
```

You then read the right slice for the current profile and feed it as the `ctx` for `initialize` — note the keys here (`:jwks`, `:base-url`, `:audience`, `:client-id`, `:kid`, `:alg`, `:scopes`) don't need to match the `:ref/...` names one-to-one by namespace; what matters is that `bindings`/`partial-resolve` find a matching key for each referent (e.g. `:ref/jwks` looks for `:jwks` in `ctx`):

```clojure
(require '[aero.core :as aero]
         '[ehr-adapter.core :as ehr])

(def config (aero/read-config "config.edn" {:profile :sandbox}))

(def ctx (get-in config [:adapters :eclinicalworks :tenant-01]))

(def adapter (ehr/initialize ctx eclinicalworks-tenant))

;; Required ref only — :title and :document-context are simply omitted from the body.
(ehr/invoke adapter :create/document-reference
            {:doc-type      {:text "Clinical Note"}
             :patient-ref   "Patient/12345"
             :content-type  "application/pdf"
             :encoded-data  "JVBERi0xLjQK..."})

;; Same call, now supplying the optional fields too.
(ehr/invoke adapter :create/document-reference
            {:doc-type          {:text "Clinical Note"}
             :patient-ref       "Patient/12345"
             :content-type      "application/pdf"
             :encoded-data      "JVBERi0xLjQK..."
             :title             "Annual Physical Summary"
             :document-context  {:period {:start "2026-01-15"}}})
```

### Things a newcomer should know

- **Switching environments is just switching `ctx`** — swap `:profile :sandbox` for `:profile :prod` in `aero/read-config`, and the exact same `eclinicalworks-tenant` template now points at production with production secrets, with zero changes to the template itself.
- **Secrets never live in source code** this way — they live in your `aero` config file (itself reading from env vars or local files outside version control), and the adapter template only ever contains `:ref/...` placeholders.
- **Use `:ref?/...` (not `:ref/...`) for any field that's genuinely optional** in the underlying API — this is especially relevant for FHIR resource bodies, where many elements are optional per the spec, and you want "not provided" to mean "omit the field" rather than "throw" or "send `null`".

