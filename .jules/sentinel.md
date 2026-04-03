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
## 2024-03-10 - [Insecure HTTP Whitelisting via Octal IP parsing and Case-Sensitivity]
**Vulnerability:** The application attempted to whitelist HTTP for local connections by checking the URL scheme and manually splitting the host string into integer octets. However, `URLComponents.scheme` preserves case (e.g., `HTTP`), allowing bypass. Furthermore, using `Int()` on string octets parses strictly in base-10, meaning an IP like `010.0.0.1` is evaluated as private (`10.0.0.1`) but actually interpreted by the network stack as octal `8.0.0.1` (a public IP), bypassing the local network filter. Lastly, failing to gracefully handle malformed URLs caused a fail-open scenario where credentials would be sent if the URL was invalid.
**Learning:** Security checks must fail closed. When validating schemes, they must be lowercased before comparison. Most importantly, never implement custom string parsing to evaluate IP addresses because differences in interpretation (e.g., octal vs base-10) between the filter and the actual networking stack (like `inet_pton`) create severe bypasses.
**Prevention:** Always lowercase URL schemes for validation. Ensure all parsing logic fails closed (e.g., via `guard let`). To evaluate IP address ranges, always use standard networking libraries like `inet_pton` (or Swift `Network` framework) to parse strings into actual memory representations before evaluating bitmasks, preventing octal interpretation vulnerabilities.
