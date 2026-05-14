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
## 2024-05-18 - [Insecure URL Scheme Parsing due to Missing `://`]
**Vulnerability:** URLs constructed without a scheme (e.g., `192.168.0.105:3000`) were improperly parsed by `URLComponents` in Swift, causing the part before the colon to be misinterpreted as the scheme. This could lead to security validation bypasses or malformed requests.
**Learning:** `URLComponents` behaves unpredictably when the scheme syntax (`://`) is completely missing from user-provided input.
**Prevention:** Always prepend a default scheme (e.g., `https://`) to raw URL strings that lack `://` before initializing `URLComponents` to ensure accurate and secure component extraction.

## 2024-05-18 - [Insecure Local Network Whitelist via String Prefix Matching]
**Vulnerability:** Private IPv4 addresses were previously verified using unsafe string prefixes (like `.hasPrefix("10.")`). This allowed malicious remote hosts like `10.com` to bypass HTTP security restrictions.
**Learning:** String prefix matching is inherently flawed for network address validation, as it fails to distinguish between IP octets and domain name components.
**Prevention:** Validate IP addresses by strictly splitting the string into numerical octets and evaluating each component independently (e.g., `10.0.0.0/8`, `192.168.0.0/16`).
