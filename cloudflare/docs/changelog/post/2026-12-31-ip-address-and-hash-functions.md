---
url: https://developers.cloudflare.com/changelog/post/2026-12-31-ip-address-and-hash-functions/
title: Basin SQL adds IP address and hash functions \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2027-01-01T09:29:21.248413+00:00
---

# Basin SQL adds IP address and hash functions · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-31-ip-address-and-hash-functions/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 31, 2026

## Basin SQL adds IP address and hash functions

[Basin SQL](https://developers.cloudflare.com/basin-sql/)[Basin](https://developers.cloudflare.com/basin/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Basin SQL](https://developers.cloudflare.com/basin-sql/) now supports functions for IP addresses and XXH3 hashes. You can filter and group network data, such as request logs, without complex and fragile parsing logic.

The new functions are:

  * `ip_in_cidr`: Checks whether an address is in a CIDR range
  * `ip_is_private`: Checks whether an address is private
  * `ip_normalize`: Converts an address to its canonical text form
  * `ip_version`: Returns `4` or `6`
  * `is_ipv4`: Checks whether a string is a valid IPv4 address
  * `is_ipv6`: Checks whether a string is a valid IPv6 address
  * `xxh3`: Returns the 64-bit non-cryptographic XXH3 hash of a string



The IP functions accept IPv4 and IPv6 addresses stored as strings. For example, this query counts requests per normalized address in a CIDR range:
    
    
    SELECT ip_normalize(client_ip) AS ip, COUNT(*) AS requests
    FROM my_namespace.access_logs
    WHERE ip_in_cidr(client_ip, '2001:db8::/32')
    GROUP BY ip_normalize(client_ip)
    ORDER BY requests DESC
    LIMIT 10

For details and examples, refer to [Network functions](https://developers.cloudflare.com/basin-sql/sql-reference/scalar-functions/#network-functions) and [Hash functions](https://developers.cloudflare.com/basin-sql/sql-reference/scalar-functions/#hash-functions).
