- Things out of servers control:

  - A client explicitly requests secure content via HTTP

    - Fixed with HTTP Strict Transport Security (HSTS)

  - A certificate authority is compromised and issues rogue certificates

    - Fixed with HTTP Public Key Pinning (HPKP)

  - Another website embeds yours in a frame and clickjacks it

    - Fixed with Content Security Policy (CSP)


- Deprecated/superceeded headers:

  - X-Content-Security-Policy
  - X-WebKit-CSP
  - X-Frame-Options
  - X-XSS-Protection

- Security sites

  - https://scotthelme.co.uk/  Analyses worldwide usage of security headers
  - https://securityheaders.io/
  - https://report-uri.io/


HTTP Strict Transport Security (HSTS)

HTTP Public Key Pinning (HPKP)

Content Security Policy (CSP)