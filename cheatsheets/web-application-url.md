# Web Application – URL

A **URL** (Uniform Resource Locator) is the unique address of a resource on the
web. It is built from several parts, and almost every one is a possible attack
point. This is the foundation for Burp Suite, which intercepts and manipulates
these requests.

## Structure

Example:
```
http://user:password@tryhackme.com:80/view-room?id=1#task3
```

| Part | Example | Meaning |
|------|---------|---------|
| Scheme / protocol | `http://` | Which protocol (http, https, ftp …) |
| Userinfo | `user:password@` | Optional credentials in the URL |
| Host / domain | `tryhackme.com` | The server's address |
| Port | `:80` | Which port (default 80 for HTTP, 443 for HTTPS) |
| Path | `/view-room` | Which resource/page on the server |
| Query string | `?id=1` | Parameters passed to the server |
| Fragment | `#task3` | A location **within** the page |

## Pentest relevance

- **Host/domain** is resolved to an IP via **DNS**.
- **Port** decides which service is addressed; omitted → browser uses the default
  (80/443).
- **Query string (`?id=1`)** is the **main attack point** – user-controllable
  input sent straight to the server. Parameters are joined with `&`
  (`?id=1&sort=name`). Classic attacks here:
  - **SQL injection** – smuggle SQL via the parameter
  - **IDOR** – change `?id=1` to `?id=2` to access another user's data
  - **XSS** – inject script code via the parameter
- **Userinfo (`user:password@`)** is bad practice: credentials in a URL end up in
  logs and browser history, easy to steal.
- **Fragment (`#task3`)** is special: handled **only by the browser**, **not sent
  to the server**, so it's usually uninteresting for server-side attacks.

## Path vs query string

- **Path** = which page/resource on the server (`/view-room`).
- **Query string** = user-specific parameters the server processes (`?id=1`) –
  this is where injection happens.
