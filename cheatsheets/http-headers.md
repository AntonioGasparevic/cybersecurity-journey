# HTTP Headers

Headers carry extra information with every HTTP request and response. Request
headers go from client (browser) to server; response headers go from server back
to client. For a pentester they reveal how a site works and often leak useful
details about the software behind it.

## Request headers (client → server)

| Header | What it does |
|--------|--------------|
| `Host` | The website you want to reach (otherwise the default host) |
| `User-Agent` | Browser and version |
| `Content-Length` | Size of the body in bytes; needed for `POST` requests (and responses). Manipulated in some attacks (e.g. request smuggling) |
| `Accept-Encoding` | Which compression methods the browser supports, so data is smaller during transport |
| `Cookie` | Sends stored data back so the server recognises the session |

## Response headers (server → client)

| Header | What it does |
|--------|--------------|
| `Set-Cookie` | Tells the browser to store data (e.g. a session ID) |
| `Cache-Control` | How long the browser may cache the data before requesting it again |
| `Content-Type` | What kind of content it is (HTML, CSS, JS, video …) so the browser knows how to handle it |
| `Content-Encoding` | Which compression method was actually used |

## Security-relevant response headers

- **`Server`** – often leaks software and version (e.g. `Apache/2.4.41`). A
  direct lead for searching known vulnerabilities.
- **`Set-Cookie` flags `HttpOnly` / `Secure`** – if missing, the cookie is
  easier to steal via XSS. A common finding in web pentests.

## CDN & WAF

A **CDN** (Content Delivery Network) sits in front of the real server. A **WAF**
(Web Application Firewall) filters malicious requests. Both can hide the real
target IP and block attacks. Covered in more depth with Burp Suite.
