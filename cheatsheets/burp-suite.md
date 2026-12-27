# Burp Suite

A tool for testing **web applications**. It sits as a **proxy between the browser
and the server** (browser → Burp → server), so it can **intercept, inspect and
modify** every request and response. Like a postman who opens every letter before
forwarding it.

## Proxy (the core)

Intercepts traffic between browser and server. You can pause a request, edit it,
and forward it. Everything else builds on this: an intercepted request is sent on
to Repeater or Intruder.

## Repeater (manual)

Take a request and send it to the target **repeatedly**, tweaking it by hand each
time. Ideal for **manual testing**, e.g. trying different SQL injection payloads,
editing, resending, watching the response.

Note: Repeater does **not** auto-bypass a WAF (Web Application Firewall). It lets
you hand-craft requests until you find one that slips past – the bypass is your
manual work.

## Intruder (automated)

Automates sending many modified requests – for brute force and fuzzing.
- **Position** = the spot in the request to test (e.g. the password field)
- **Payload** = the values to try (e.g. a password list)

### Attack types

The difference is how positions and payloads interact.

| Type | How it works |
|------|--------------|
| **Sniper** | One payload set, tests **one position at a time**. Others stay at their original value. Best for single-position attacks. Requests = payloads × positions. |
| **Battering Ram** | One payload set, puts the **same payload in ALL positions** at once. Use when the same value appears in several spots. |
| **Pitchfork** | **Multiple** payload sets, **one per position**, run in **lockstep** (fixed pairs): user1+pass1, user2+pass2 … |
| **Cluster Bomb** | **Multiple** payload sets, tries **every combination** (all against all). |

**Pitchfork vs Cluster Bomb** with users `[admin, user]` and passwords `[123, abc]`:
- Pitchfork (fixed pairs): `admin+123`, `user+abc` → 2 requests
- Cluster Bomb (all combos): `admin+123`, `admin+abc`, `user+123`, `user+abc` → 4 requests

Rule of thumb: Pitchfork = **fixed pairs**, Cluster Bomb = **all against all**
(more requests, but thorough when you don't know which pairs match).

## Decoder

A Burp tool to **transform data**: **encode, decode, and hash**.

Web apps often send data encoded, not in plaintext, so you need to convert
between formats to read intercepted data or build payloads. Typical flow:
intercept a request with a Base64 parameter → decode it → change it → re-encode
it → send it on.

Common encodings:
- **URL encoding** – special characters in URLs, e.g. `%20` = space
- **Base64** – data as letters and digits
- **HTML entities**, **Hex** (ASCII in hexadecimal)

**Why it matters:** payloads often must be **encoded** to pass through correctly
(e.g. special characters in a URL) or to bypass simple filters. **Hashing:**
sometimes an app expects a hash (e.g. an MD5 password) instead of plaintext –
Decoder generates it quickly.
