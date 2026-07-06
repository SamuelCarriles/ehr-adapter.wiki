The `:auth` map configures how the adapter authenticates with the EHR system. Authentication is modeled as **two separate sequences**:

```clojure
:auth {:initial [...]   ;; required — runs once when `initialize` is called
       :refresh [...]}  ;; optional — runs later when the token needs renewal
```

- **`:initial`** `[Required]` A vector of authentication layers executed in order. The result becomes the adapter's initial auth state.
- **`:refresh`** `[Optional]` A separate vector used to renew the token later. **If omitted, `:initial` is reused.** Only provide `:refresh` if token renewal requires a different flow (e.g., using `refresh_token` grant instead of `client_credentials`).

Each layer is a map with a `:type` key. The engine runs them top to bottom, **threading a single context map through all of them** — each layer can read what previous layers produced.

## Critical: Auth State Shape Requirement

**Every auth sequence (`:initial` and `:refresh`) must end with a state map containing these keys:**

| Key            | Required? | Description                                                                                                                                           |
|----------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:token`       | **Yes**   | The actual token value (e.g., "Bearer xyz123...").                                                                                                    |
| `:token-type`  | **Yes**   | The token type (e.g., "Bearer").                                                                                                                      |
| `:expires-at`  | No        | Unix timestamp (seconds) when the token expires. If omitted, the adapter assumes the token never expires.                                             |
| `:refresh-token` | No      | A refresh token for obtaining new access tokens without re-authenticating.                                                                            |

**Why this matters:** The engine uses these exact keys internally for:
- Injecting the `Authorization` header into every authenticated request
- Checking if the token is expired before each `invoke` call
- Triggering proactive token refresh when needed

If your final layer doesn't produce this shape, the adapter **cannot function** — it will fail at runtime when trying to use the auth state.

## The `:normalize` Strategy: Your Friend for Shape Compliance

Most EHR systems don't return tokens in the exact shape the engine expects. The `:normalize` layer exists to bridge this gap.

**Key points:**
1. **If your last layer already returns `:token`, `:token-type`, etc. in the correct format, you don't need `:normalize` at all.**
2. **`:normalize` is partial** — you only specify the keys that need transformation. Missing keys are left as-is from the previous layer's output.
3. **`:expires-in` → `:expires-at` conversion** — `:normalize` automatically converts relative expiration (seconds from now) to absolute timestamp (Unix epoch).

**Example — Only normalize what's needed:**
```clojure
;; Previous layer returns: {:token "abc123" :token-type "Bearer" :expires_in 3600}
;; Notice: :expires_in (snake_case) instead of :expires-at (kebab-case)

{:type        :normalize
 :expires-in  [:body :expires_in]}  ;; Only transform this one key
 ;; :token and :token-type are passed through unchanged
```

**Example — Full normalization:**
```clojure
;; Previous layer returns: {:body {:access_token "abc123" :token_type "Bearer" :expires_in 3600}}

{:type        :normalize
 :token       [:body :access_token]
 :token-type  [:body :token_type]
 :expires-in  [:body :expires_in]}
```

**Example — No normalization needed:**
```clojure
;; Custom handler that already returns the correct shape:
{:type    :custom
 :handler (fn [opts req-handler]
            {:token "abc123"
             :token-type "Bearer"
             :expires-at (+ (System/currentTimeMillis) 3600000)})}
 ;; No :normalize layer needed!
```

## Dynamic References: `:ref/...` and `:bindings`

Layers can reference values produced by previous layers or supplied via the `ctx` argument to `initialize`.

**Step 1 — `:bindings` pulls data from the context into named slots:**
```clojure
{:bindings {:secret [:client :secret]}}
```
This extracts `[:client :secret]` from the context and makes it available as `:secret`.

**Step 2 — `:ref/your-name` resolves to the bound value:**
```clojure
{:type          :oauth2
 :client-secret :ref/secret}
```

If a `:ref/...` cannot be resolved, the engine throws immediately with a detailed error showing the unresolved reference and the full context.

## Authentication Strategies

### Strategy: `:basic-auth`

The simplest strategy. Base64-encodes credentials. By itself, it does **not** make an HTTP request unless you provide `:options {:request {...}}`.

| Key        | Required? | Description                                                                                                                                           |
|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:type`    | **Yes**   | Must be `:basic-auth`.                                                                                                                                |
| `:username`| **Yes**   | Non-blank string.                                                                                                                                     |
| `:password`| **Yes**   | Non-blank string.                                                                                                                                     |
| `:options` | No        | If omitted, returns `{:token "<base64>", :token-type "Basic"}`. If provided with `{:request {...}}`, executes that request with the Basic header.    |

**Example A — Hold credentials, send on every request:**
```clojure
{:type     :basic-auth
 :username "integrator_app"
 :password "SecurePassword987!"}
;; Returns: {:token "aW50ZWdyYXRvcl9hcHA6U2VjdXJlUGFzc3dvcmQ5ODch" :token-type "Basic"}
```

**Example B — Exchange Basic Auth for a token:**
```clojure
{:type     :basic-auth
 :username "integrator_app"
 :password "SecurePassword987!"
 :options  {:request {:method :post
                      :url    "https://auth.ehr.com/v2/login"}}}
;; Makes HTTP request, returns raw response (you'll need :normalize after this)
```

### Strategy: `:oauth2`

Standard OAuth2 Client Credentials flow. **Always** performs an HTTP request to `:token-url`.

| Key              | Required? | Description                                                                                                                                           |
|------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:type`          | **Yes**   | Must be `:oauth2`.                                                                                                                                    |
| `:token-url`     | **Yes**   | No trailing slash.                                                                                                                                    |
| `:grant-type`    | **Yes**   | Usually `"client_credentials"`.                                                                                                                       |
| `:client-id`     | **Yes**   |                                                                                                                                                       |
| `:client-secret` | **Yes**   |                                                                                                                                                       |
| `:scopes`        | No        | Vector of strings (e.g., `["system/Patient.read"]`). Joined with spaces automatically.                                                                |
| `:options`       | No        | `{:request {...}}` merged into the token request (extra headers, form-params, etc.).                                                                  |

**Example:**
```clojure
{:type          :oauth2
 :token-url     "https://auth.ehr.com/v2/oauth2/token"
 :grant-type    "client_credentials"
 :client-id     "client_usr_prod_01x"
 :client-secret "super-secret-oauth-string-xyz"
 :scopes        ["system/Patient.read"]}
;; Returns raw HTTP response (you'll need :normalize after this)
```

### Strategy: `:smart-on-fhir/backend-services`

SMART on FHIR Backend Services flow (RFC 7523). Signs a JWT locally with a private key and exchanges it for a token.

| Key                | Required? | Description                                                                                                                                           |
|--------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:type`            | **Yes**   | Must be `:smart-on-fhir/backend-services`.                                                                                                            |
| `:client-id`       | **Yes**   |                                                                                                                                                       |
| `:token-url`       | **Yes**   | No trailing slash.                                                                                                                                    |
| `:audience`        | **Yes**   | No trailing slash. Used as the JWT `aud` claim. Usually identical to `:token-url`.                                                                    |
| `:scopes`          | **Yes**   | Vector of strings.                                                                                                                                    |
| `:key-id`          | **Yes**   | Matches the JWT `kid` header.                                                                                                                         |
| `:algorithm`       | **Yes**   | **Must be a keyword** (e.g., `:rs384`, `:es384`). A string will fail validation.                                                                      |
| `:private-key`     | Conditional | PEM-encoded string **or** single JWK map. Provide this **or** `:private-key-set`, never both.                                                     |
| `:private-key-set` | Conditional | JWKS map (`{:keys [...]}`). The engine picks the right key by matching `:key-id` against each key's `:kid`.                                         |

**Example:**
```clojure
{:type             :smart-on-fhir/backend-services
 :client-id        "my-smart-app-id"
 :token-url        "https://fhir.epic.com/oauth2/token"
 :audience         "https://fhir.epic.com/oauth2/token"
 :scopes           ["system/Group.read" "system/Patient.read"]
 :key-id           "prod-key-v1"
 :algorithm        :rs384
 :private-key      "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"}
;; Returns raw HTTP response (you'll need :normalize after this)
```

### Strategy: `:normalize`

Reshapes a previous layer's response into the standard token-state shape. Does **not** make an HTTP request.

| Key              | Required? | Description                                                                                                                                           |
|------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:type`          | **Yes**   | Must be `:normalize`.                                                                                                                                 |
| `:token`         | No        | Extraction path (e.g., `[:body :access_token]`). Only specify if the key name/format differs from `:token`.                                           |
| `:token-type`    | No        | Extraction path (e.g., `[:body :token_type]`). Only specify if needed.                                                                                |
| `:expires-in`    | No        | Extraction path to seconds. Converted to absolute `:expires-at` timestamp. Only specify if needed.                                                    |
| `:refresh-token` | No        | Extraction path for refresh token. Only specify if needed.                                                                                            |

**Remember:** All keys are optional. Only specify the ones that need transformation.

### Strategy: `:custom`

Escape hatch for proprietary flows or steps that don't fit built-in strategies.

| Key        | Required? | Description                                                                                                                                           |
|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:type`    | **Yes**   | Must be `:custom`.                                                                                                                                    |
| `:handler` | **Yes**   | Clojure function called as `(handler options request-handler)`. **Must return a map with the auth state shape** (`:token`, `:token-type`, etc.).      |
| `:options` | No        | Whatever map your handler needs.                                                                                                                      |

**Example:**
```clojure
{:type    :custom
 :handler (fn [opts req-handler]
            ;; Your custom logic here
            ;; MUST return the correct shape:
            {:token "abc123"
             :token-type "Bearer"
             :expires-at (+ (System/currentTimeMillis) 3600000)})
 :options {:some-config "value"}}
```

## HTTP Request Option Shape

Several strategies accept `:options {:request {...}}` to merge into or trigger an HTTP call. The inner request map can contain: `:method`, `:url`, `:headers`, `:body`, `:form-params`, `:query-params`, `:timeout-ms`, `:content-type`, `:accept`.

**Rule:** If you specify `:method`, you must also specify `:url`, and vice versa.

## Complete Two-Layer Example

```clojure
:auth {:initial [{:type          :oauth2
                  :token-url     "https://auth.ehr.com/v2/oauth2/token"
                  :grant-type    "client_credentials"
                  :client-id     "client_usr_prod_01x"
                  :client-secret "super-secret-oauth-string-xyz"
                  :scopes        ["system/Patient.read"]}

                 {:type       :normalize
                  :token      [:body :access_token]
                  :token-type [:body :token_type]
                  :expires-in [:body :expires_in]}]}
```

Layer 1 fetches the token (returns raw HTTP response), layer 2 normalizes it into the shape the engine needs.