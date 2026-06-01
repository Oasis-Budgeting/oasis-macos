## 2026-03-07 - [Insecure Default URL Scheme]
**Vulnerability:** The API client defaulted to `http` for network requests when a URL scheme was omitted, risking unencrypted transmission of sensitive data and credentials.
**Learning:** Defaulting to plaintext HTTP can easily expose authentication tokens and financial data over insecure networks. Clients should strictly enforce HTTPS by default.
**Prevention:** Always default to `https` when constructing URLs from user input or configuration that lacks an explicit scheme to ensure secure communication by default.
## 2024-05-18 - [Insecure Token Storage via AppStorage]
**Vulnerability:** The authentication token `oasis.authToken` was stored in plaintext using SwiftUI's `@AppStorage`, which writes data unencrypted to `UserDefaults`.
**Learning:** `UserDefaults` should never be used to store sensitive information like passwords or session tokens as it can be easily read on a compromised or backed-up device.
**Prevention:** Always use the `Security` framework (`Keychain`) to persist sensitive credentials. A simple `TokenManager` utilizing `kSecClassGenericPassword` can be implemented to handle secure reads and writes.
## 2024-03-05 - Secure Memory Management for SwiftUI State
**Vulnerability:** Sensitive `@State` variables (like `formPassword`) retaining credentials in memory post-usage.
**Learning:** SwiftUI's declarative nature doesn't guarantee timely memory clearing of `@State` string properties. Passwords lingered in `formPassword` after login success/failure and after user disconnection, increasing memory exposure risk.
**Prevention:** Explicitly clear sensitive state variables immediately after their necessary scope (e.g., using `defer` blocks in authentication methods, or explicitly during `disconnect`).
## 2025-03-08 - [Insecure Keychain Token Storage via Missing Accessibility Key]
**Vulnerability:** The authentication token `oasis.authToken` was stored in the Keychain without specifying an accessibility attribute (`kSecAttrAccessible`). This could allow the token to be accessed when the device is locked or compromised.
**Learning:** When saving items to the Keychain, it's crucial to specify an accessibility attribute to ensure the data is only available when necessary (e.g., when the device is unlocked).
**Prevention:** Always include the `kSecAttrAccessible` key in Keychain storage queries for sensitive data, and set it to `kSecAttrAccessibleWhenUnlocked` (or an appropriate stricter value) to enforce data protection.
## 2026-06-01 - [Insecure URL Parsing & Plaintext Communication]
**Vulnerability:** The API client used `URLComponents(string:)` directly on raw user input without enforcing a scheme. By default, it failed open to `https`, but allowed users to enter `http://` for external domains, bypassing the intent of secure connections. Furthermore, inputs like `192.168.0.105:3003` (missing a scheme) were misinterpreted by `URLComponents` as having `192.168.0.105` as the scheme and `3003` as the path, causing parsing failures.
**Learning:** `URLComponents` in Swift behaves strictly according to RFC 3986 and will not assume an `http`/`https` scheme. If `://` is missing, the text before the first colon is parsed as the scheme. Relying on this without normalization, or failing to strictly enforce HTTPS via a whitelist for local networks, leads to insecure connections and broken URL generation.
**Prevention:** Always normalize raw user input to ensure a scheme exists (e.g., prepending `https://` if `://` is missing) before using `URLComponents`. When enforcing HTTPS, use a fail-closed whitelist for `http` exceptions (like localhost or RFC1918 IPs) and propagate clear security errors up the stack.
