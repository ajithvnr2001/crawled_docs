---
url: https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-525/
title: Error 525 \u00b7 Cloudflare Support docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:50.835460+00:00
---

# Error 525 · Cloudflare Support docs

> Source: https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-525/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Support](https://developers.cloudflare.com/support/)
  3. /…

[Troubleshooting](https://developers.cloudflare.com/support/troubleshooting/)[HTTP Status Codes](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/)

  4. /[Cloudflare 5xx errors](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/)
  5. /Error 525



# Error 525

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewError 525: SSL handshake failed Common causes Resolution Diagnose with Origin Analytics Key exchange compliance requirements

## Error 525: SSL handshake failed

Cloudflare can return `525` when the [TLS handshake ↗︎](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) with an origin fails.

This error can occur whenever Cloudflare uses TLS to connect to a destination. Examples include HTTPS requests from Workers and origin connections in **Full** , **Full (strict)** , or **Strict (SSL-Only Origin Pull)** mode.

With [Flexible](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/), Cloudflare uses HTTP to reach the origin for HTTPS requests on port `443`. On other supported HTTPS ports, such as `8443`, Cloudflare uses **Full** mode and can return `525`.

### Common causes

  * The origin stops the handshake before it sends a certificate.
  * The origin does not accept the hostname that Cloudflare sends through SNI.
  * Cloudflare and the origin have no TLS version, [cipher suite](https://developers.cloudflare.com/ssl/origin-configuration/cipher-suites/), or key exchange group in common.



### Resolution

Compare the time of the `525` error with the TLS errors in your origin server logs. Make sure that your server can present a certificate for the hostname that Cloudflare requests. Compare the TLS versions, cipher suites, and key exchange groups that each side supports.

For related origin connection errors, refer to the matching error.

What happened | Error  
---|---  
The origin refused the connection. | [521](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-521/)  
The connection or TLS handshake with the origin timed out. | [522](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-522/)  
In a strict mode, Cloudflare received a certificate that failed validation. For example, the hostname did not match. | [526](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-526/)  
  
Note

For intermittent errors, [enable Apache TLS logging ↗︎](https://cwiki.apache.org/confluence/display/HTTPD/DebuggingSSLProblems#Enable_SSL_logging) or [increase the nginx error log level ↗︎](https://docs.nginx.com/nginx/admin-guide/monitoring/logging/).

If your origin needs a certificate, you can install a [Cloudflare Origin CA certificate](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/). If your origin IP address changes often, refer to [Dynamic DNS updates](https://developers.cloudflare.com/dns/manage-dns-records/how-to/managing-dynamic-ip-addresses/).

### Diagnose with Origin Analytics

Use [Origin Analytics](https://developers.cloudflare.com/speed/origin-analytics/) to check whether SSL handshake failures are affecting specific endpoints. The **Origin status codes** chart shows when Cloudflare received no HTTP response from your origin (`originResponseStatus` of `0`), which can indicate TLS negotiation failures. Cross-reference these timestamps with your origin SSL error logs to pinpoint the cause.

### Key exchange compliance requirements

In the dashboard, go to **SSL/TLS** > **Overview** > **Configure** > **Origin connection & post-quantum encryption**. Turning off **Automatic key exchange** leaves the compliance requirements in place.

A TLS 1.3 handshake fails if the server supports none of the groups that Cloudflare offers. For example, Cloudflare can return `525` in these cases.

  * You select **Post-quantum hybrid** and the server supports only classical groups.
  * You select **FIPS** and the server supports only `X25519`.
  * You select both and the server supports no hybrid group that meets both requirements.



Before TLS 1.3, a server needs ECDHE to meet the **FIPS** requirement. Static RSA key exchange does not meet that requirement. An RSA certificate can still work with ECDHE-RSA.

Review every server behind the hostname and any third-party APIs that [Workers](https://developers.cloudflare.com/workers/) call through `fetch()`. If only some requests fail, compare the groups that each server supports.

Configure the affected destinations to meet your requirements. If your policy permits it, clear the incompatible requirement and select **Save**.

Note

Cloudflare does not recommend a specific compliance setting. The appropriate choice depends on your organization's compliance obligations. For details, refer to [Automatic key exchange](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/).

[PreviousError 524](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-524/)[NextError 526](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-526/)

Was this helpful?

YesNo
