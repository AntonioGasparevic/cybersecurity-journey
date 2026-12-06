# HTTP Status Codes

HTTP status codes tell the client how the server handled a request. For a
pentester they are essential: during enumeration (e.g. directory brute-forcing
with gobuster or ffuf) you read nothing but status codes to decide what is worth
attacking.

## The five classes

| Range | Class | Meaning |
|-------|-------|---------|
| 1xx | Informational | The first part of the request was accepted; the client may send the rest |
| 2xx | Success | The request was successful |
| 3xx | Redirection | The request is sent on to another resource (another URL, etc.) |
| 4xx | Client Errors | Something was wrong in the client's request |
| 5xx | Server Errors | Something went wrong on the server side |

## Codes that matter in pentesting

| Code | Meaning | Why it matters |
|------|---------|----------------|
| `200` | OK | The resource exists and is accessible |
| `301` / `302` | Redirect (permanent / temporary) | Often redirects to a login; reveals structure |
| `401` | Unauthorized | **Authentication** is missing – worth testing logins / default creds |
| `403` | Forbidden | The resource **exists** but access is denied → target for a "403 bypass" |
| `404` | Not Found | Does not exist – the "ignore this" signal when brute-forcing |
| `500` | Internal Server Error | You broke something → often a hint at a possible flaw (e.g. SQL injection) |

## 401 vs 403 (important distinction)

- **401 Unauthorized** really means *not authenticated*: "I don't know who you
  are, identify yourself first." Invites credential testing / brute force.
- **403 Forbidden**: "I understood the request but you may not access it, and
  authenticating may not help." Blocked by server-side file permissions, access
  control rules (e.g. IP allowlist), a WAF, or missing role despite being logged
  in. Interesting because the resource is confirmed to exist.

## Enumeration tip

Tools like `gobuster` or `ffuf` try thousands of paths and sort the responses by
status code. Anything returning `200`, `301` or `403` is interesting; `404` gets
thrown away.
