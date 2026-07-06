# Network Configuration (`:network`)

The `:network` map is where you plug in your actual HTTP client, configure request/response transformation layers (middlewares), and define how the adapter handles network failures and retries.

## Fields Reference

| Key                | Type       | Required? | Description                                                                                                                                           |
|--------------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `:request-handler` | `Function` | **Yes**   | The core HTTP client function that performs the network call (e.g., `babashka.http-client/request`, `clj-http.client/request`).                         |
| `:middlewares`     | `Vector`   | **Yes**   | A non-empty vector of functions that wrap the request handler. The first middleware (index 0) is the innermost wrapper, closest to the handler.       |
| `:client`          | `Any`      | No        | An optional HTTP client instance passed to the request handler. Useful for connection pooling, custom SSL contexts, or pre-configured clients.        |
| `:retries`         | `Integer`  | No        | Maximum number of retry attempts after the initial failure. Minimum `1`.                                                                              |
| `:retry-delay-ms`  | `Integer`  | No        | Base wait time in milliseconds before the next retry. **Required if `:retries` is set.**                                                              |
| `:retry-strategy`  | `Keyword`  | No        | `:linear` (fixed delay) or `:exponential` (doubles each attempt). Defaults to `:linear` if omitted.                                                   |
| `:retry-on`        | `Vector`   | No        | Specific HTTP status codes that should trigger a retry (e.g., `[500 502 503]`). Network exceptions (timeouts, connection refused) always retry.       |
| `:before-retry`    | `Function` | No        | Optional callback invoked right before sleeping and retrying. Signature: `(before-retry response request attempt delay-ms)`.                          |

## Deep Dive

### Middlewares (`:middlewares`)

**You must provide at least one middleware.** This first middleware (at index 0) is the **translation layer** that adapts your HTTP client's request/response format to the adapter's internal format. Without it, the adapter cannot communicate with your HTTP client.

Middlewares are standard Ring-style wrapper functions. The adapter applies them using `reduce`, which means:

- **Index 0** = innermost wrapper (closest to `:request-handler`)
- **Last index** = outermost wrapper (first to see the request, last to see the response)

**Example:**
```clojure
:middlewares [client-adapter/wrap json/wrap logging/wrap]
```

This creates the chain: `(logging/wrap (json/wrap (client-adapter/wrap request-handler)))`

- `client-adapter/wrap` (index 0) translates between babashka's format and the adapter's format
- `json/wrap` handles JSON serialization/deserialization
- `logging/wrap` logs requests and responses

**Typical setup:**
```clojure
:middlewares [bb-http-client/wrap jsonista/wrap]
```

### Retry Logic
Retries are synchronous and only apply to the HTTP call itself.

- **Co-dependency rule:** If you set `:retries`, you must also set `:retry-delay-ms`. Validation will fail otherwise.
- **Network vs HTTP errors:** Connection timeouts, DNS failures, and other `Throwable` events always trigger a retry, regardless of `:retry-on`. HTTP status codes only trigger a retry if explicitly listed.
- **`:before-retry` callback:** Useful for logging, alerting, or dynamic delay adjustment. If it throws, the error is logged but the retry proceeds normally. It cannot cancel a retry.

### HTTP Client (`:client`)
Some HTTP clients accept an optional client object. Passing it here allows the adapter to reuse connections, apply TLS configurations, or inject custom interceptors without changing the `:request-handler` signature.

## Key Rules & Gotchas

1. **No `:timeout-ms` here.** Timeouts are configured per-request inside operation definitions (`:request {:timeout-ms 5000}`) or at the HTTP client level.
2. **Token refresh is independent of retries.** The adapter proactively refreshes expired tokens before each `invoke`. A `401 Unauthorized` from the EHR will **not** auto-retry unless you explicitly add `401` to `:retry-on`.
3. **Zero retries = fast fail.** If `:retries` is omitted, requests succeed or fail on the first attempt with no overhead.
4. **Middleware order matters.** Place the client adapter at index 0, then add transformation middlewares in order of how close they should be to the handler.

## Examples

### Basic Setup
```clojure
:network {:request-handler babashka.http-client/request
          :middlewares     [bb-http-client/wrap jsonista/wrap]}
```

### With Resilient Retries
```clojure
:network {:request-handler babashka.http-client/request
          :middlewares     [bb-http-client/wrap jsonista/wrap]
          :retries         3
          :retry-delay-ms  200
          :retry-strategy  :exponential
          :retry-on        [502 503 504]
          :before-retry    (fn [resp req attempt delay]
                             (log/warnf "Retry %d after %dms. Last response: %s"
                                        attempt delay (or (:status resp) (.getMessage resp))))}
```

### With Pre-configured Client
```clojure
(require '[babashka.http-client :as http])

(def my-client (http/client {:timeout 10000
                             :follow-redirects true}))

:network {:request-handler http/request
          :client          my-client
          :middlewares     [bb-http-client/wrap]}
```

---
**Next:** [Authentication Strategies](#) • [Endpoint Operations](#) • [OperationGroups](#) • [IO Transformers](#)