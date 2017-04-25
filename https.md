# HTTPS Value proposition

* Protection 
  * From [cookie hijacking](https://codebutler.github.io/firesheep/)

* Imporance of Authenticity
  * [DNS Hijacking](https://www.gohacking.com/dns-hijacking/)
    * This is changing a computers DNS settings to resolve to a different DNS
  * Phishing
  * Malicious host file entries

## HTTPS Fundamentals

* Certificate Authorities
  * Firefox has its own list of trusted root CAs, Chrome and IE honor the Windows cert manager list

* Debugging
  * [badssl.com](https://badssl.com/)

## Securing the Application

* Understanding mixed content: //some.domain.com is a way of specifying a protocol relative path, and will thus inherit the scheme from the parent resource

* Secure cookies: Only sent over HTTPS

## Overcoming Perceived Barriers to HTTPS

* Perceived impact on server performance: https://istlsfastyet.com/
* Perceived impact on client performance: http://www.httpvshttps.com/  vs  https://www.httpvshttps.com/ (https is over http2)
* Using LetsEncrypt for free
  * Automatically enable HTTPS on your website with EFF's [Certbot](https://certbot.eff.org/), deploying Let's Encrypt certificates. Supports automatic renewal of certs too (as LetsEncrypt certs are for three months)
  * [Web Hosting who support Lets Encrypt](https://community.letsencrypt.org/t/web-hosting-who-support-lets-encrypt/6920)
* Using CloudFlare for free
  * Proxies sites, with certs issued from itself
  * Can also inject security headers e.g. HSTS
  * Automatic HTTPS rewrites option (negates issues with browser compatibility of CSP-based alternative)
  * Supports HTTP2 for content too, thus fast duplex communication with browser

## Beyond the Basics

* TLS and HTTPS acronyms
  * SNI: Server Name Indication: Multiple certificates for one IP address
  * SAN: Subject Alternative Name: Combine multiple domain names on one certificate
  * PFS: Perfect Forward Secrecy: Protects past sessions against future key compromise
  * DNSSEC: Domain Name System Security Extensions: Protects against forged DNS records
  * DANE: DNS Based Authentication of Named Entities: Specifies the certificate keys at the DNS level
  * CAA: Certificate Authority Authorization: Specifies allowable CAs for the domain at the DNS level
  * CRL: Certificate Revocation List: List of revoked certificates maintained by the CA
  * OCSP: Online Certificate Status Protocol: List of revoked certificates maintained by the CA
  * PKP: Public Key Pinning: Ensures a client will only accept predefined certificates

* https://www.ssllabs.com/

* Extended Validation Certificates
  * Perception they are becoming less useful for indicating trust to users as, for instance, newer version of Chrome shows secure green indicator for standard certificates

* Other reasons to adopt HTTPS
  * Improves SEO: Google consider HTTPS in pagerank
  * The referrer header is protected on links to non-secure sites
    * Theres also a [security policy for referrer headers](https://scotthelme.co.uk/a-new-security-header-referrer-policy/) to cover the HTTPS to HTTPS scenario
  * [Brotli](https://opensource.googleblog.com/2015/09/introducing-brotli-new-compression.html) compression is HTTPS only

* HTTPS Blind Spots
  * Parent page HTTP, linking to HTTPS sub-pages e.g. login, user cannot trust parent page even though child link is HTTPS as parent page could have been compromised