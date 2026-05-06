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

## 2025-05-06 - Strict Fail-Closed HTTPS Enforcement and URL Parsing in Swift
**Vulnerability:** URL parsing logic relying on `URLComponents(string:)` can mistakenly interpret a raw hostname/IP (e.g., `192.168.0.105:3003`) as having the `192.168.0.105` portion act as the `scheme`, resulting in bypassed scheme checks and fallback to insecure connections (HTTP). Furthermore, validating IP prefixes (like `hasPrefix("10.")`) creates a severe bypass vulnerability with public domains (like `10.com`).
**Learning:** In Swift, you must preprocess user-provided URLs to guarantee a scheme (e.g., prepending `https://`) before passing it to `URLComponents`. When enforcing HTTPS, the check must be "fail-closed" (i.e. throw an error if the scheme is NOT explicitly `https`), rather than a blocklist. Local IP validation must strictly split by octets and compare integer ranges to avoid spoofing.
**Prevention:** Always use a default secure scheme prefixing before URL component parsing. Ensure strict fail-closed scheme validation. Do not rely on string prefix matching for security boundaries like network allow-lists; evaluate octets numerically.
