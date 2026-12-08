---
url: https://developers.cloudflare.com/workers-vpc/reference/cli-commands/
title: CLI commands \u00b7 Cloudflare Workers VPC
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:43.177170+00:00
---

# CLI commands · Cloudflare Workers VPC

> Source: https://developers.cloudflare.com/workers-vpc/reference/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers VPC](https://developers.cloudflare.com/workers-vpc/)
  3. /Reference
  4. /CLI commands



# CLI commands

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Create, inspect, update, and delete Workers VPC services from the command line using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) or [Wrangler](https://developers.cloudflare.com/workers/wrangler/).

Both CLIs interact with the same Workers VPC API:

  * All Workers VPC commands call the remote Cloudflare API and do not run against a local simulation.
  * Updating a service sends a `PUT` request that replaces the entire service configuration. Inspect the current configuration with `get` first (`cf workers-vpc services get <SERVICE_ID>` or `wrangler vpc service get <SERVICE_ID>`) and include every field and TLS setting you want to keep.



The following [`cf`](https://developers.cloudflare.com/cf/) commands manage Workers VPC services. When creating or updating a service, pass `--host-network-tunnel-id` with `--host-ipv4` or `--host-ipv6`, and pass `--host-resolver-network-tunnel-id` with `--host-hostname`.

## `workers-vpc services create`

Creates a new Workers VPC connectivity service in the account.
    
    
    cf workers-vpc services create [options]

  * `--host-ipv4``string`

The host.ipv4 field

  * `--host-network-tunnel-id``string`

The host.network.tunnel_id field

  * `--host-ipv6``string`

The host.ipv6 field

  * `--host-hostname``string`

The host.hostname field

  * `--host-resolver-network-resolver-ips``string`

The host.resolver_network.resolver_ips field

  * `--host-resolver-network-tunnel-id``string`

The host.resolver_network.tunnel_id field

  * `--name``string` required

The name field

  * `--tls-settings-cert-verification-mode``string`

TLS certificate verification mode for the connection to the origin.

    * `"verify_full"` — verify certificate chain and hostname (default)
    * `"verify_ca"` — verify certificate chain only, skip hostname check
    * `"disabled"` — do not verify the server certificate at all

`disabled` cannot be combined with `certificate_authority`: a custom CA is only used to verify the server certificate.

  * `--tls-settings-certificate-authority``string`

UUID of the custom CA certificate or chain.

  * `--tls-settings-client-certificate``string`

UUID of the mTLS client certificate and private key.

  * `--type``"tcp" | "http"` required

The type field

  * `--http-port``number`

The http_port field

  * `--https-port``number`

The https_port field

  * `--app-protocol``"postgresql" | "mysql"`

The app_protocol field

  * `--tcp-port``number`

The tcp_port field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `workers-vpc services delete`

Removes a single Workers VPC connectivity service by its ID. Any Worker bindings referencing this service will stop working.
    
    
    cf workers-vpc services delete <service-id>

  * `<SERVICE-ID>``string` required

Service ID

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `workers-vpc services get`

Fetches a single Workers VPC connectivity service by its ID.
    
    
    cf workers-vpc services get <service-id>

  * `<SERVICE-ID>``string` required

Service ID

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `workers-vpc services list`

Lists the Workers VPC connectivity services in the account.
    
    
    cf workers-vpc services list [options]

  * `--type``"tcp" | "http"`

Type

  * `--page``number`

Current page in the response

  * `--per-page``number`

Max amount of entries returned per page

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `workers-vpc services update`

Updates an existing Workers VPC connectivity service by its ID.
    
    
    cf workers-vpc services update <service-id> [options]

  * `<SERVICE-ID>``string` required

Service ID

  * `--host-ipv4``string`

The host.ipv4 field

  * `--host-network-tunnel-id``string`

The host.network.tunnel_id field

  * `--host-ipv6``string`

The host.ipv6 field

  * `--host-hostname``string`

The host.hostname field

  * `--host-resolver-network-resolver-ips``string`

The host.resolver_network.resolver_ips field

  * `--host-resolver-network-tunnel-id``string`

The host.resolver_network.tunnel_id field

  * `--name``string` required

The name field

  * `--tls-settings-cert-verification-mode``string`

TLS certificate verification mode for the connection to the origin.

    * `"verify_full"` — verify certificate chain and hostname (default)
    * `"verify_ca"` — verify certificate chain only, skip hostname check
    * `"disabled"` — do not verify the server certificate at all

`disabled` cannot be combined with `certificate_authority`: a custom CA is only used to verify the server certificate.

  * `--tls-settings-certificate-authority``string`

UUID of the custom CA certificate or chain.

  * `--tls-settings-client-certificate``string`

UUID of the mTLS client certificate and private key.

  * `--type``"tcp" | "http"` required

The type field

  * `--http-port``number`

The http_port field

  * `--https-port``number`

The https_port field

  * `--app-protocol``"postgresql" | "mysql"`

The app_protocol field

  * `--tcp-port``number`

The tcp_port field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




The following [Wrangler](https://developers.cloudflare.com/workers/wrangler/) commands manage Workers VPC services.

## `vpc service create`

Create a new VPC service

npmyarnpnpm
    
    
    npx wrangler vpc service create <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>
    
    
    yarn wrangler vpc service create <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>
    
    
    pnpm wrangler vpc service create <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>

  * `<NAME>``string` required

The name of the VPC service

  * `--type``string` required

The type of the VPC service

  * `--tcp-port``number`

TCP port number

  * `--app-protocol``string`

Application protocol for the TCP service

  * `--http-port``number`

HTTP port (default: 80)

  * `--https-port``number`

HTTPS port number (default: 443)

  * `--ipv4``string`

IPv4 address for the host [conflicts with --ipv6]

  * `--ipv6``string`

IPv6 address for the host [conflicts with --ipv4]

  * `--hostname``string`

Hostname for the host

  * `--resolver-ips``string`

Comma-separated list of resolver IPs

  * `--tunnel-id``string` required

UUID of the Cloudflare tunnel

  * `--cert-verification-mode``string`

TLS certificate verification mode for the connection to the origin




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `vpc service delete`

Delete a VPC service

npmyarnpnpm
    
    
    npx wrangler vpc service delete <SERVICE-ID>
    
    
    yarn wrangler vpc service delete <SERVICE-ID>
    
    
    pnpm wrangler vpc service delete <SERVICE-ID>

  * `<SERVICE-ID>``string` required

The ID of the service to delete




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `vpc service get`

Get a VPC service

npmyarnpnpm
    
    
    npx wrangler vpc service get <SERVICE-ID>
    
    
    yarn wrangler vpc service get <SERVICE-ID>
    
    
    pnpm wrangler vpc service get <SERVICE-ID>

  * `<SERVICE-ID>``string` required

The ID of the VPC service




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `vpc service list`

List VPC services

npmyarnpnpm
    
    
    npx wrangler vpc service list
    
    
    yarn wrangler vpc service list
    
    
    pnpm wrangler vpc service list

Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `vpc service update`

Update a VPC service

npmyarnpnpm
    
    
    npx wrangler vpc service update <SERVICE-ID> --name <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>
    
    
    yarn wrangler vpc service update <SERVICE-ID> --name <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>
    
    
    pnpm wrangler vpc service update <SERVICE-ID> --name <NAME> --type <TYPE> --tunnel-id <TUNNEL-ID>

  * `<SERVICE-ID>``string` required

The ID of the VPC service to update

  * `--name``string` required

The name of the VPC service

  * `--type``string` required

The type of the VPC service

  * `--tcp-port``number`

TCP port number

  * `--app-protocol``string`

Application protocol for the TCP service

  * `--http-port``number`

HTTP port (default: 80)

  * `--https-port``number`

HTTPS port number (default: 443)

  * `--ipv4``string`

IPv4 address for the host [conflicts with --ipv6]

  * `--ipv6``string`

IPv6 address for the host [conflicts with --ipv4]

  * `--hostname``string`

Hostname for the host

  * `--resolver-ips``string`

Comma-separated list of resolver IPs

  * `--tunnel-id``string` required

UUID of the Cloudflare tunnel

  * `--cert-verification-mode``string`

TLS certificate verification mode for the connection to the origin




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




[PreviousHardware requirements](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/hardware-requirements/)[NextTroubleshoot and debug](https://developers.cloudflare.com/workers-vpc/reference/troubleshooting/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-vpc/reference/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
