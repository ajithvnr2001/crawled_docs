---
url: https://developers.cloudflare.com/workers/wrangler/install-and-update/
title: Install/Update Wrangler \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:48.492203+00:00
---

# Install/Update Wrangler · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/wrangler/install-and-update/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Wrangler](https://developers.cloudflare.com/workers/wrangler/)
  4. /Install/Update Wrangler



# Install/Update Wrangler

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstall WranglerCheck your Wrangler versionUpdate WranglerCertificate errorsRelated resources

Wrangler is a command-line tool for building with Cloudflare developer products.

## Install Wrangler

To install [Wrangler ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/wrangler), ensure you have [Node.js ↗︎](https://nodejs.org/en/) and [npm ↗︎](https://docs.npmjs.com/getting-started) installed.

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For setup instructions, refer to [Install `vp` globally ↗︎](https://viteplus.dev/guide/#install-vp-globally). You can use `vp env` without adding Vite+ to your project.

Wrangler System Requirements

We support running the Wrangler CLI with the [Current, Active, and Maintenance ↗︎](https://nodejs.org/en/about/previous-releases) versions of Node.js. Your Worker will always be executed in `workerd`, the open source Cloudflare Workers runtime.

Wrangler is only supported on macOS 13.5+, Windows 11, and Linux distros that support glib 2.35. This follows [`workerd`'s OS support policy ↗︎](https://github.com/cloudflare/workerd?tab=readme-ov-file#running-workerd).

Wrangler is installed locally into each of your projects. This allows you and your team to use the same Wrangler version, control Wrangler versions for each project, and roll back to an earlier version of Wrangler, if needed.

To install Wrangler within your Worker project, run:

npmyarnpnpmbun
    
    
    npm i -D wrangler@latest
    
    
    yarn add -D wrangler@latest
    
    
    pnpm add -D wrangler@latest
    
    
    bun add -d wrangler@latest

Since Cloudflare recommends installing Wrangler locally in your project (rather than globally), the way to run Wrangler will depend on your specific setup and package manager. Refer to [How to run Wrangler commands](https://developers.cloudflare.com/workers/wrangler/commands/#how-to-run-wrangler-commands) for more information.

Caution

If Wrangler is not installed, running `npx wrangler` will use the latest version of Wrangler.

## Check your Wrangler version

To check your Wrangler version, run:
    
    
    npx wrangler --version
    // or
    npx wrangler -v

## Update Wrangler

To update the version of Wrangler used in your project, run:

npmyarnpnpmbun
    
    
    npm i -D wrangler@latest
    
    
    yarn add -D wrangler@latest
    
    
    pnpm add -D wrangler@latest
    
    
    bun add -d wrangler@latest

## Certificate errors

If your network uses TLS inspection, for example through a corporate proxy or VPN, Wrangler does not trust the certificate that the network presents. Wrangler commands then fail with the following output:
    
    
    ▲ [WARNING] Wrangler detected that a corporate proxy or VPN might be enabled on your machine, resulting in API calls failing due to a certificate mismatch. It is likely that you need to install the missing system roots provided by your corporate proxy vendor.
    
    ▲ [WARNING] A fetch request failed, likely due to a connectivity issue.
    
    ✘ [ERROR] fetch failed

If your login has expired, Wrangler reports the same problem as `Your auth token has expired and could not be refreshed because the Cloudflare auth server could not be reached`. Other Node.js tools report it as `SELF_SIGNED_CERT_IN_CHAIN` or `UNABLE_TO_VERIFY_LEAF_SIGNATURE`.

To fix this, obtain your organization's CA certificate in PEM format. If your organization uses Cloudflare Gateway, [download the Cloudflare root certificate](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/user-side-certificates/manual-deployment/#1-download-a-cloudflare-root-certificate). Then set the [`NODE_EXTRA_CA_CERTS` ↗︎](https://nodejs.org/api/cli.html#node_extra_ca_certsfile) environment variable to the path of the certificate:
    
    
    export NODE_EXTRA_CA_CERTS="/path/to/company-ca.pem"

To keep the setting for new terminal sessions, add this line to your shell profile, for example `~/.zshrc` or `~/.bashrc`.
    
    
    $env:NODE_EXTRA_CA_CERTS="C:\path\to\company-ca.pem"

To keep the setting for new PowerShell sessions, add this line to your PowerShell profile. To find the profile path, run `echo $PROFILE`.
    
    
    set NODE_EXTRA_CA_CERTS=C:\path\to\company-ca.pem

To keep the setting for new Command Prompt windows, run `setx NODE_EXTRA_CA_CERTS C:\path\to\company-ca.pem`. `setx` does not change the current window.

Node.js reads `NODE_EXTRA_CA_CERTS` only when it starts, so set it before you run Wrangler. The variable applies to every Wrangler command in that session, including `wrangler dev`, where it also lets `fetch()` requests from your Worker trust the certificate. To confirm that Wrangler can reach the Cloudflare API, run:

npmyarnpnpm
    
    
    npx wrangler whoami
    
    
    yarn wrangler whoami
    
    
    pnpm wrangler whoami

Do not set `NODE_TLS_REJECT_UNAUTHORIZED=0` to work around this error. It disables certificate verification entirely.

## Related resources

  * [Commands](https://developers.cloudflare.com/workers/wrangler/commands/) \- A detailed list of the commands that Wrangler supports.
  * [Configuration](https://developers.cloudflare.com/workers/wrangler/configuration/) \- Learn more about Wrangler's configuration file.



[PreviousOverview](https://developers.cloudflare.com/workers/wrangler/)[NextMigrate from Wrangler v3 to v4](https://developers.cloudflare.com/workers/wrangler/migration/update-v3-to-v4/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/wrangler/install-and-update.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
