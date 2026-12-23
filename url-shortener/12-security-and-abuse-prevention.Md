# 12. Security and Abuse Prevention

## 12.1 Overview

Security is an important consideration for a URL shortener because users can submit arbitrary destination URLs and share shortened links publicly.

An attacker could potentially abuse the platform to:

- Distribute phishing links.
- Hide malicious destinations behind a trusted domain.
- Generate large numbers of URLs through automated requests.
- Access or modify URLs belonging to other users.
- Exploit vulnerabilities in the application's redirect or preview functionality.

Our security strategy focuses on protecting user accounts, preventing unauthorized access, validating submitted URLs, and reducing platform abuse.

## 12.2 URL Validation and Malicious URLs

A URL shortener can be abused to hide malicious destinations behind a trusted domain.

For example:

```text
https://short.ly/abc123
```

The shortened URL may redirect users to a phishing website.

Since users recognize and trust the shortener's domain, they may not realize where the link actually leads.

### URL validation

When users submit a destination URL, the application should perform structural validation.

Validation rules include:

- Allow only HTTP and HTTPS schemes.
- Reject dangerous schemes such as `javascript:`, `data:`, and `file:`.
- Validate URL syntax.
- Enforce maximum URL length.
- Reject malformed URLs.

However, structural validation does not guarantee that a destination is trustworthy.

For example:

```text
https://malicious-example.com
```

This URL may be structurally valid and use HTTPS while still hosting phishing content.

### Additional protection

We can introduce multiple layers of protection:

- Domain blocklists and threat-intelligence services.
- Automated malicious URL detection.
- Periodic rescanning of previously submitted URLs.
- User reporting for suspicious links.
- Rate limiting to prevent automated URL abuse.

HTTPS validation alone cannot determine whether a website is safe.

## 12.3 Authentication and Authorization

Authentication and authorization are two different security concepts.

- **Authentication:** Determines who the user is.
- **Authorization:** Determines what the authenticated user is allowed to do.

### Authentication requirements

Shortly requires authentication for URL management operations.

| Operation | Authentication required |
|---|---|
| Create shortened URL | Yes |
| Delete shortened URL | Yes |
| Update destination URL | Yes |
| View private analytics | Yes |
| Open shortened URL | No |

Redirecting users must remain publicly accessible because people should be able to open shared shortened URLs without creating an account.

### Authorization and ownership

Authentication alone is insufficient.

Suppose User A creates a shortened URL, and User B attempts to delete it.

Even though User B is authenticated, the application must verify that User B owns the URL.

We should enforce ownership checks in the backend.

Example:

```php
$url = Url::where('user_id', auth()->id())
    ->findOrFail($id);

$url->delete();
```

We should never trust a `user_id` supplied by the client. The authenticated user's ID must come from the server-side authentication context.

### Laravel Policies

For more structured authorization, we can use Laravel Policies.

```php
public function delete(User $user, Url $url): bool
{
    return $url->user_id === $user->id;
}
```

Controller:

```php
$this->authorize('delete', $url);

$url->delete();
```

This ensures that authorization is enforced independently of frontend behavior.

### Broken Object Level Authorization (BOLA)

BOLA occurs when an application allows an authenticated user to access or modify another user's resources by changing an object identifier.

For example:

```http
GET /api/urls/123/analytics
```

An attacker might change the identifier:

```http
GET /api/urls/456/analytics
```

If URL `456` belongs to another user, the backend must reject the request.

Frontend checks are useful for user experience, but they cannot replace backend authorization because clients can send requests directly through tools such as Postman or curl.

### 403 vs 404

There are two possible responses when a user requests a resource they do not own.

- `403 Forbidden`: The resource exists, but the user does not have permission to access it.
- `404 Not Found`: The resource is not available to the requesting user.

For private URL management and analytics endpoints, Shortly can return `404` for resources that do not belong to the authenticated user.

This prevents attackers from discovering whether another user's resource exists.

Example:

```php
$url = Url::where('user_id', auth()->id())
    ->findOrFail($id);
```

Laravel returns `404` when the URL is not found within the authenticated user's resources.

## 12.4 Password Security

User passwords must never be stored in plaintext.

Shortly should use a dedicated password hashing algorithm such as Argon2id or bcrypt.

### Hashing vs Encryption

- Encryption is reversible when the correct decryption key is available.
- Hashing is designed to be one-way, meaning the original password cannot practically be recovered from its hash.

### Password hashing flow

During registration:

1. The user submits a password.
2. The application hashes the password.
3. The resulting hash is stored in MySQL.

During login:

1. The user submits their password.
2. The application retrieves the stored password hash.
3. The application verifies the submitted password against the stored hash.
4. Authentication succeeds or fails.

### Password hashing with Laravel

```php
use Illuminate\Support\Facades\Hash;

// Registration
$hashedPassword = Hash::make($request->password);

// Login verification
$isValid = Hash::check(
    $request->password,
    $user->password
);
```

### Why not SHA-256?

SHA-256 is designed to be fast.

This makes it unsuitable for password storage because attackers can attempt large numbers of password guesses quickly.

Password hashing algorithms such as Argon2id and bcrypt are deliberately computationally expensive, making brute-force attacks harder.

### Understanding salts

A salt is a randomly generated value added to a password during hashing.

Consider two users with the same password:

```text
User A: password123
User B: password123
```

Without different salts, the same password and hashing configuration would produce identical hashes.

With unique random salts:

```text
User A: password123 + salt_A → hash_A
User B: password123 + salt_B → hash_B
```

The resulting hashes are different.

Salts help prevent attackers from identifying users with identical passwords and make precomputed attacks such as rainbow-table attacks less effective.

Modern password hashing algorithms such as Argon2id and bcrypt handle salt generation automatically.

## 12.5 HTTPS and Transport Security

All communication between users and Shortly should use HTTPS.

Without HTTPS, an attacker who can observe network traffic may intercept sensitive information, including:

- Login credentials.
- Authentication tokens.
- Session cookies.
- Private API data.

This type of attack is commonly associated with Man-in-the-Middle (MITM) attacks.

### How HTTPS protects communication

HTTPS uses TLS (Transport Layer Security) to provide:

1. **Confidentiality:** Encrypts communication so unauthorized parties cannot easily read it.
2. **Integrity:** Helps detect unauthorized modification of transmitted data.
3. **Authentication:** Uses digital certificates to help browsers verify the server's identity.

Shortly should enforce HTTPS across the entire application, not only authentication endpoints.

Additional measures include:

- Redirect HTTP traffic to HTTPS.
- Enable HTTP Strict Transport Security (HSTS).
- Use secure session cookies.
- Keep TLS configuration up to date.

### Authentication token storage

HTTPS protects data while it travels across the network. It does not protect data after it reaches the browser.

For example, storing authentication tokens in `localStorage` introduces risks.

```javascript
localStorage.setItem('token', 'user-auth-token');
```

If an attacker exploits a Cross-Site Scripting (XSS) vulnerability, malicious JavaScript could access the token.

```javascript
const token = localStorage.getItem('token');
```

The attacker could potentially steal it and impersonate the user.

### HttpOnly cookies

For browser-based applications, HttpOnly cookies are an option for storing authentication credentials.

Important cookie attributes:

- `HttpOnly`: Prevents JavaScript from directly reading the cookie.
- `Secure`: Ensures the browser sends the cookie only over HTTPS.
- `SameSite`: Helps mitigate cross-site request forgery.

However, HttpOnly does not eliminate XSS vulnerabilities. Malicious JavaScript running on the application can still make authenticated requests because the browser automatically attaches the cookie.

Cookie-based authentication also requires appropriate CSRF protection.

### Additional browser security

Shortly should consider:

- Input validation and output escaping.
- Content Security Policy (CSP).
- CSRF protection.
- Secure cookie configuration.

## 12.6 Open Redirect Vulnerability

An open redirect occurs when an application redirects users to arbitrary destinations without properly validating or restricting the destination.

For example:

```text
https://short.ly/redirect?url=https://malicious-site.com
```

If the application blindly redirects to the supplied URL, attackers can abuse the trusted `short.ly` domain.

Users may trust the shortened domain without realizing that the final destination is malicious.

### Prevention

Shortly should never blindly redirect users to a destination supplied through an arbitrary query parameter.

Instead, the redirect endpoint should:

1. Receive a short code.
2. Look up the corresponding destination in the database or cache.
3. Retrieve the previously stored destination URL.
4. Return an HTTP redirect response.

Example:

```php
$url = Url::where('short_code', $shortCode)
    ->firstOrFail();

return redirect()->away($url->original_url);
```

The destination should be validated when the shortened URL is initially created.

This prevents arbitrary redirect destinations from being injected into the redirect endpoint.

However, validating a destination URL does not guarantee that the destination will remain safe forever.

A previously legitimate HTTPS website could later become compromised or host phishing content.

## 12.7 Server-Side Request Forgery (SSRF)

Server-Side Request Forgery (SSRF) occurs when an attacker tricks an application server into making requests to unintended destinations.

Consider a future feature in Shortly that generates website previews by fetching submitted URLs from the backend.

For example, a user submits:

```text
http://internal-service/
```

If the backend fetches this URL without appropriate restrictions, it may access internal services that are not publicly accessible.

These could include:

- Internal APIs.
- Private databases.
- Administrative services.
- Cloud infrastructure endpoints.

The important distinction is that the request originates from the application server, which may have access to resources unavailable to an ordinary internet user.

### DNS Rebinding

Checking a URL's IP address only once is not sufficient.

Consider this scenario:

1. An attacker submits a domain.
2. During validation, DNS resolves the domain to a public IP address.
3. The application considers the destination acceptable.
4. When the backend actually makes the request, DNS resolves the same domain to an internal IP address.
5. The backend unknowingly sends a request to an internal service.

This is a form of DNS rebinding.

### SSRF Prevention

If Shortly introduces server-side URL fetching, we should implement:

- Allow only HTTP and HTTPS schemes.
- Reject private, loopback, link-local, and other restricted IP ranges.
- Validate DNS resolution results.
- Pin the validated IP for the actual connection while preserving correct TLS hostname verification.
- Revalidate every redirect destination.
- Apply outbound network restrictions.
- Use isolated infrastructure for URL preview generation.

Network-level restrictions are especially important because application-level validation alone may not prevent every SSRF scenario.

### Architectural Consideration

Shortly does not need to fetch destination websites simply to redirect users.

Avoiding unnecessary server-side requests reduces security risks and operational complexity.

If website previews are introduced later, they should run through an isolated service with strict outbound network restrictions.

## 12.8 Security Summary

The following table summarizes the main security mechanisms considered in Shortly.

| Security concern | Proposed protection |
|---|---|
| Malicious destination URLs | URL validation and threat-intelligence checks |
| Automated URL creation | Shared Redis rate limiting |
| Unauthorized URL management | Authentication and ownership checks |
| BOLA / IDOR | Backend authorization policies |
| Password exposure | Argon2id or bcrypt password hashing |
| Network interception | HTTPS / TLS |
| Browser token theft | HttpOnly and Secure cookies |
| Cross-site scripting | Output escaping and CSP |
| Cross-site request forgery | CSRF protection |
| Open redirects | Redirect only to stored destinations |
| SSRF | IP validation and outbound network restrictions |
| Malicious shortened links | Reporting and periodic rescanning |

## 12.9 Conclusion

Security in Shortly requires multiple layers of protection rather than relying on a single validation mechanism.

Authentication protects user accounts, authorization protects user-owned resources, and URL validation helps prevent malformed or dangerous destinations.

HTTPS protects communication, while secure cookie configuration helps protect browser-based authentication.

The redirect endpoint remains publicly accessible, but URL management and private analytics require authentication and ownership verification.

Finally, abuse detection, rate limiting, malicious URL checks, and SSRF prevention help protect the platform from misuse.

The goal is to build a URL shortener that remains publicly accessible for redirects while protecting its users, data, and infrastructure.