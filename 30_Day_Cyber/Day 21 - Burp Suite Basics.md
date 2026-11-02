# Day 21 - Burp Suite Basics (Nov 02)

Spent today getting familiar with Burp Suite Community Edition, which acts as an intercepting proxy between my browser and web applications.

I walked through setting up the built-in Chromium browser (which is way easier than fighting with system proxy settings and installing CA certs manually in Firefox, though I also noted how to import PortSwigger's CA cert for HTTPS interception). Once the proxy is listening on `127.0.0.1:8080`, every HTTP/HTTPS request pauses in the Intercept tab so you can read or modify headers, parameters, and cookies before forwarding it.

Explored the main tabs I'll actually use:
- **Proxy -> HTTP history**: Keeps a log of every request and response without needing Intercept turned on the whole time.
- **Repeater**: Probably the most useful tab. You send a captured request to Repeater (`Cmd+R` / `Ctrl+R`), tweak a parameter or header, and resend it as many times as you want while watching the response diff.
- **Intruder**: Automates fuzzing or brute-forcing payloads against parameters, though the Community Edition throttles it heavily.
- **Decoder**: Quick built-in tool for URL, Base64, HTML, and hex encoding/decoding.

Tested Intercept and Repeater against a local practice target to see how changing a hidden form field or cookie value affects the server response. Definitely makes web testing much more transparent than guessing in browser DevTools.
