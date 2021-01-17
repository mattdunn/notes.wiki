## Things out of servers control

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
  - https://securityheaders.com/ Analyse specific site for usage of security headers
  - https://report-uri.io/ Tools to collect and analyse CSP info and build a CSP header


## HTTP Strict Transport Security (HSTS)

    ```
    Strict-Transport-Security: max-age=31536000; includeSubdomains; preload
    ```

  - https://scotthelme.co.uk/hsts-cheat-sheet/

  - Sites that redirect user from HTTP to HTTPS via 301 redirect are susceptible to:
    - Man in the middle attack
    - SSL strip attack

  - All browsers default to insecure HTTP scheme when no scheme provided

  - HSTS is a response header to instruct browser to only interact with server via HTTPS connections, including when no scheme provided

  - Protects against downgrade attacks

  - Relies on "trust on first use" (TOFU); first request must successfully reach server for HSTS header to be returned

  - After first request successful, subsequent attempts by browser to access insecure HTTP scheme result in a 307 Internal/Temporary Redirect to HTTPS scheme, with a Non-Authorative-Reason: HSTS response header 

  - max-age directive

    - The period for which insecure requests cannot be made
    - 31536000 is seconds which is a year
    - The duration is reset on every receipt of the response header (sliding expiration) 
    - Can be reset in Chrome: chrome://net-internals/#hsts

  - includeSubdomains

    - is required for preload

  - preload

    - Preloading hardcodes it into the browser
      - protects against trust on first use issue
    - Chrome provides https://hstspreload.appspot.com to do this, but other browsers use the same list
    - If domain appears in Chrome net-internals tool in static section, then its preloaded

  - IE before 11 doesn't support HSTS

## HTTP Public Key Pinning (HPKP)

    ```
    Public-Key-Pins: pin-sha256=[pin1]; pin-sha256=[pin2]; max-age: 2592000; report-uri=[uri]; includeSubdomains
    ```

  - https://scotthelme.co.uk/hpkp-cheat-sheet/

  - Website must serve a specific certificate

  - Protects against CA being compromised

  - Allows trusted certificates to be whitelisted 

  - Also relies on TOFU

  - pin-sha256 directive

    - Must always have two pins specified
    - Thumbprint can be from any certificate in the chain e.g. intermediate
    - Can also be the thumbprint of the Certificate Signing Request (CSR)

    - How to generate thumbprint for a certificate
    ```
    openssl x509 -pubkey < my.cert | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary  | openssl base64 
    ```

    - How to generate thumbprint for a CSR
    ```
    openssl req -pubkey < my.cert | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary  | openssl base64 
    ```

    - Best practice for pins

      - Pin the public cert
      - Pin a CSR
      - Pin a backup CSR

  - max-age directive

    - The period for which a pinned certificate must be served
    - Units are in seconds: 2592000 is about a month
    - The duration is reset on every receipt of the response header (sliding expiration) 

  - report-uri directive

    - In August 2015, no browser implements this directive

  - includeSubdomains

    - All subdomains must also use the same pins
    - Implies the pinned certificate is a wildcard cert, or multi-domain
    - Risk of DOSing users if a subdomain acquires a new certificate

  - Public-Key-Pins-Report-Only header

    - Won't block, only report
    - But depends on reporting being implemented

  - Which sites are implementing it?

    - github.com


## Content Security Policy (CSP)

  - Whitelisting what a site can run

  - What problem does it solve

    - XSS Demonstration: https://www.youtube.com/watch?v=K0noqLisW_c

    - Typical XSS attack vectors:
      - Embedding external resources in the page
      - Writing script to the page source
      - Modifying the DOM

    - Example hackable site
     - http://hackyourselffirst.troyhunt.com/
     - http://troy.hn/harlemshakescript

  - CSP header
    ```
    Content-Security-Policy: script-src 'self' 'unsafe-inline' 'unsafe-eval'[uris]; style-src 'self' 'unsafe-inline'[uris]; img-src 'self' [uris]; frame-src [uris]; font-src 'self' [uris]; report-uri [uri]
    ```

    - https://scotthelme.co.uk/csp-cheat-sheet/
    - Declares approved sources of content that a page can load
    - Also declares how scripts and styles may be embedded in a page

  - Declaring content sources

    - keywords
      - *: anywhere
      - none: nowhere
      - self: originating site

    - hosts
      - Explicit hosts: https://somesite.com
      - Wildcard hosts: https://*.somesite.com
      - Scheme: https:

  - default-src directive
    ```
    Content-Security-Policy: default-src 'self'
    ```

    - The default source for other directives if they aren't explicitly specified

  - script-src directive
    ```
    Content-Security-Policy: script-src 'self' https://js-agent.newrelic.com
    ```

  - style-src directive
    ```
    Content-Security-Policy: style-src 'self' https://cdnjs.cloudflare.com
    ```

  - img-src directive
    ```
    Content-Security-Policy: img-src 'self' https://www.google.com
    ```

  - font-src directive
    ```
    Content-Security-Policy: font-src 'self' https://cdnjs.cloudflare.com
    ```

  - object-src directive
    ```
    Content-Security-Policy: object-src 'none'
    ```

  - media-src directive
    ```
    Content-Security-Policy: media-src 'none'
    ```

  - child-src directive
    ```
    Content-Security-Policy: child-src 'none'
    ```

    - iframes

  - connect-src directive
    ```
    Content-Security-Policy: connect-src 'self'
    ```

    -  XMLHttpRequest, WebSocket and EventSource connections

  - unsafe-inline

    - If used with script-src or style-src, allows inline script/styles to be defined

    - Hashes can be used to permit specific inlined scripts to execute, whilst restricting any other inline scripts not explicitly specified. They need to be recalculated if the source script is changed. 

    - Nonces can be specified on inline scripts and then the script-src directive to overcome the issue of having to recalculate a script blocks hash if it changes.

  - unsafe-eval

    - Allows javascript eval to be performed

  - frame-ancestors directive

    - 'none' states that no other site can host the target site in an iFrame
    - Note that the request for the site is still issued by the browser

  - report-uri directive

    - Browser posts CSP violations to provided URI

  - Report Only header
    ```
    Content-Security-Policy-Report-Only: same directives as Content-Security-Policy
    ```
  - Zero-Risk CSP Setup

    - Use report only header
    - Start with default-src 'self' and build up based on console errors
    - Build CSP to support site as it is today (e.g. unsafe inline etc)
    - Configure the report-uri directive to report violations

  - Upgrade Insecure Requests

    - Can be specified either as a directive, or a meta tag in the source
    - Upgrades all refs to HTTPS, including to third-party resources
    - https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/upgrade-insecure-requests

  - Block All Mixed Content
    - Does what it says
    - Can be specified either as a directive, or a meta tag in the source
    - https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/block-all-mixed-content

## Tools

- [CSP Fiddler Extension](https://github.com/david-risney/CSP-Fiddler-Extension)
- [NWebSec for ASP.NET](https://github.com/NWebsec/NWebsec)