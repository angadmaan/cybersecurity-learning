# Day 17 - Web Security (Oct 29)

Started the web security section today by reviewing how HTTP works under the hood before jumping into vulnerabilities.

Sent a few test requests with `curl -v` to see raw request and response headers. Looking at status codes (`200`, `301`, `401`, `403`, `404`, `500`), `Set-Cookie` flags, and response headers makes web behavior way easier to follow than just clicking around in a browser.

Spent time on cookies and browser security controls:
- `HttpOnly`: stops JavaScript (`document.cookie`) from reading the cookie, which limits damage from XSS.
- `Secure`: ensures the cookie is only sent over HTTPS.
- `SameSite` (`Strict` or `Lax`): helps defend against Cross-Site Request Forgery (CSRF) by controlling when cookies are sent on cross-origin requests.

Also reviewed the Same-Origin Policy (SOP) and CORS. SOP prevents a random site on one origin (scheme + host + port) from reading data from another origin in your browser. CORS is the controlled way servers relax SOP using headers like `Access-Control-Allow-Origin`. A common misconfiguration I read about is setting `Access-Control-Allow-Origin: *` alongside credentials, or blindly reflecting whatever `Origin` header the client sends.

Checked security headers like `Content-Security-Policy` (CSP), `X-Frame-Options` (stops clickjacking), and `Strict-Transport-Security` (HSTS) on a couple of real websites with `curl -I` just to see what production sites actually return.
