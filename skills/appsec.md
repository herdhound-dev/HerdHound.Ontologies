---
name: appsec
description: Secure coding patterns (OWASP Top 10) for any language. Use when writing or reviewing code that handles input, queries, processes, files, HTTP, auth, crypto, cookies, serialization or HTML output, and when a HerdHound appsec rule blocks or warns.
---

# Application security

## Blocked: write the safe form instead
| Flaw | Safe pattern |
|---|---|
| **SQL built from values** (`+`, `$"…{x}"` into Dapper/ADO/`FromSqlRaw`, untagged `` `…${x}` ``, f-strings, `%`, `.format`, `Sprintf`, Ruby `#{}`, PHP `"$x"`) | Parameters `@p` / `$1` / `?` / `:name`; Dapper anonymous objects; EF `FromSql` / `SqlQuery` / `ExecuteSql` with interpolation; tagged `$queryRaw` / `` sql`…` ``; allow-listed identifiers |
| **Shell commands built from values** (`shell=True`, `os.system`, `exec(`…`)`, `cmd /c` with interpolation, `sh -c`, `Invoke-Expression $x`) | Argument lists: `subprocess.run([...])`, `execFile` / `spawn` without shell, `ProcessStartInfo.ArgumentList`, `exec.Command(name, args...)` |
| **TLS validation off** (`verify=False`, callback `=> true`, `rejectUnauthorized: false`, `InsecureSkipVerify`, `-SkipCertificateCheck`) | Trust the private CA; `dotnet dev-certs https --trust` / mkcert for local development |
| **Fast hash for passwords** (MD5/SHA-x) | Argon2id, scrypt, bcrypt, PBKDF2 600k+; use the framework's password hasher |
| **Unsafe deserialization** (BinaryFormatter, `TypeNameHandling` ≠ None, pickle, `yaml.load`, `ObjectInputStream`, `unserialize`) | System.Text.Json, `yaml.safe_load`, `json`, typed DTOs |
| **JWT validation off** (`ValidateLifetime = false`, alg `none`, `verify_signature: False`, `ParseUnverified`) | Validate signature, issuer, audience, lifetime and allowed algorithms; sign test tokens properly |

## Warned: fix it, or say why it is fine here
- **Crypto:**
  - MD5/SHA-1 (only for non-security checksums), DES/3DES/RC4, ECB, RSA < 2048, low KDF iterations → AES-GCM, SHA-256+, RSA 3072+ / ECDSA
  - `Math.random` / `System.Random` / `random` for tokens → a CSPRNG (`RandomNumberGenerator`, `crypto.randomBytes`, `secrets`, `crypto/rand`)
- **Access control:**
  - CORS any-origin → explicit origins from configuration
  - open redirects → `LocalRedirect` / `Url.IsLocalUrl` / an allow list
  - request input in file paths → resolve the path and check it stays under the base directory
  - request input in outgoing URLs (SSRF) → allow-list hosts, block private IP ranges
  - mass assignment (`create(req.body)`, `fields='__all__'`) → DTOs
  - CSRF off → keep it on for cookie auth
- **Output:** `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `Html.Raw`, `|safe`, `{!! !!}` → text bindings, or sanitize with DOMPurify / HtmlSanitizer / bleach.
- **Configuration:**
  - XML DTD/entities on → off
  - cookies without HttpOnly/Secure/SameSite → set all three
  - stack traces or debug mode reaching clients → ProblemDetails, details only in logs
  - NoSQL operator injection → type-checked values
  - unsafe C functions → bounded functions

## Related ontologies
- Hard-coded secrets: `iac.ttl`
- Logged secrets: `secrets.ttl`
- `eval`/`exec`: `clean-code.ttl`

`herdhound harness explain <Concept>` shows each pattern's details.
