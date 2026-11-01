# Day 20 - Cross-Site Scripting (Nov 01)

Covered Cross-Site Scripting (XSS) today. If SQLi is injecting commands into a database, XSS is injecting JavaScript into a victim's browser via a vulnerable website.

Broke down the three types in my notes:
- **Reflected XSS**: The payload is in the request (usually a URL query parameter like `?search=<script>...</script>`) and gets echoed right back in the server's response without encoding. Needs the victim to click a crafted link.
- **Stored XSS**: The payload gets saved in the database (like in a comment, bio, or forum post) and runs for every user who loads that page. Much worse because no special link is needed.
- **DOM-based XSS**: The server doesn't even have to reflect the payload; client-side JavaScript reads from a source like `location.hash` or `location.search` and writes it unsafely into a sink like `innerHTML`.

Read about what attackers actually do with XSS beyond popping `alert(1)` in labs: stealing session cookies (if `HttpOnly` isn't set), reading CSRF tokens, redirecting users, or making requests on the user's behalf inside their authenticated session.

For prevention, context-aware output encoding (turning `<` into `&lt;`, etc.) is the main fix, along with using safe DOM APIs like `textContent` instead of `innerHTML`. A strict Content Security Policy (CSP) that blocks inline scripts acts as a solid backup layer if encoding is missed somewhere.
