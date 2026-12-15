# Secure Coding Checklist

## Input handling

- Validate input on the server with allowlists and type constraints.
- Reject unexpected fields and values before processing.
- Keep decoded and raw values separate when security decisions depend on them.
- Use framework-provided encoders for the output context.

## Database access

- Use parameterized queries or an ORM's bound parameters.
- Apply least-privilege database accounts.
- Treat query results as untrusted for HTML, logs, and downstream services.

## Authentication and sessions

- Use established identity frameworks and password hashing libraries.
- Rotate or invalidate session identifiers after authentication and privilege changes.
- Set cookies with appropriate `Secure`, `HttpOnly`, and `SameSite` attributes.
- Fail closed for authorization decisions.

## Authorization

- Verify both route access and object ownership.
- Do not rely on hidden controls or client-side checks.
- Separate read, write, and administrative permissions explicitly.

## Output and errors

- Encode HTML, JavaScript, CSS, URL, and header values appropriately for their context.
- Use generic user-facing errors.
- Log security events with stable categories and redact sensitive values.

## Dependencies and configuration

- Pin supported dependencies and review updates.
- Disable debug features in production-like environments.
- Keep secrets outside source code and command-line arguments.
- Run automated tests after security fixes.

## Regression test example

Every security fix should answer:

- Does the authorized positive case still work?
- Are unauthorized cases denied consistently?
- Does the fix preserve the intended API or UI behavior?
- Can a malformed or unexpected value cause a repeated failure or leak?
