# Module 03 Learning Notes

## Web application request lifecycle

1. The browser resolves and connects to the server.
2. The browser sends an HTTP request containing a method, path, headers, and optional body.
3. Middleware validates, authenticates, and authorizes the request.
4. Application code retrieves or modifies data.
5. The server sends an HTTP response containing status, headers, and body.
6. The browser renders or processes the response.

## HTTP, cookies, and sessions

- An HTTP request method describes the intended operation, such as `GET`, `POST`, `PUT`, or `DELETE`.
- Status codes summarize outcomes, for example `200`, `301`, `400`, `401`, `403`, and `500`.
- Cookies carry state metadata; secure cookie attributes include `Secure`, `HttpOnly`, and an appropriate `SameSite` value.
- Sessions should use unpredictable identifiers and expire or invalidate on logout and privilege changes.
- Authentication verifies identity. Authorization determines permitted actions.

## OWASP risk categories

Review [`owasp-top-10.md`](owasp-top-10.md) for the study map.

## Secure design questions

- What does the server trust, and why?
- Which identities and roles can access each resource?
- Are authorization decisions enforced for every object, not only every route?
- Are inputs accepted only as specific, validated values?
- Are errors informative to users but not overly revealing to attackers?
- Are security headers, cookies, TLS, logs, and dependencies configured deliberately?

## Review exercises

1. Trace one benign login or profile request from browser to database and back.
2. Draw authentication and authorization trust boundaries.
3. Identify one place where server-side validation must exist even if client-side validation exists.
4. Convert an OWASP alert into a verified, evidence-based finding.
5. Describe how a fix should be tested with both positive and negative cases.
