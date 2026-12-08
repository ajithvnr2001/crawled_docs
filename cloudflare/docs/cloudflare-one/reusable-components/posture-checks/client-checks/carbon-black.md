---
url: https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/carbon-black/
title: Carbon Black \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:22.708450+00:00
---

# Carbon Black · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/carbon-black/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Reusable components[Posture checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/)

  4. /[Cloudflare One Client checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/)
  5. /Carbon Black



# Carbon Black

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesConfigure the Carbon Black check

Cloudflare One can check if [Carbon Black ↗︎](https://www.carbonblack.com/) is running on a device to determine if a request should be allowed to reach a protected resource.

## Prerequisites

  * Carbon Black agent is deployed on the device.
  * Cloudflare One Client is [deployed](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/) on the device. For a list of supported modes and operating systems, refer to [Cloudflare One Client Checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/).




## Configure the Carbon Black check

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Reusable components** > **Posture checks**.

  2. Go to **Cloudflare One Client checks** and select **Add a check**.

  3. Select **Carbon Black**.

  4. You will be prompted for the following information:

     1. **Name** : Enter a unique name for this device posture check.
     2. **Operating system** : Select your operating system. You will need to configure one posture check per operating system (macOS and Windows currently supported).
     3. **Application Path** : Enter the full path to the Carbon Black process to be checked (for example, `c:\program files\CarbonBlack\CarbonBlack.exe`).
     4. **Signing certificate thumbprint (recommended)** : Enter the thumbprint of the publishing certificate used to sign the binary. This proves the binary came from Carbon Black and is the recommended way to validate the process.
     5. **SHA-256 (optional)** : Enter a SHA-256 value. This is used to validate the SHA256 signature of the binary and ensures the integrity of the binary file on the device. Note: do not fill out this field unless you strictly control updates to Carbon Black, as this will change between versions.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Create one Carbon Black check per operating system with [`cf zero-trust devices posture rules create`](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cli-commands/#cf-zero-trust-devices-posture-rules-create):
    
    
    cf zero-trust devices posture rules create \
      --name "Carbon Black on Windows" \
      --type carbonblack \
      --match '[{"platform":"windows"}]' \
      --input-operating-system windows \
      --input-path 'C:\Program Files\CarbonBlack\CarbonBlack.exe' \
      --input-thumbprint <THUMBPRINT>

  * `--match` and `--input-operating-system`: The operating system to run the check on. Set both to the same value.
  * `--input-path`: The full path to the Carbon Black process. Wrap paths that contain spaces or backslashes in single quotes.
  * `--input-thumbprint`: (Recommended) The signing certificate thumbprint of the binary.
  * `--input-sha256`: (Optional) The SHA-256 value of the binary. Only set this value if you strictly control Carbon Black updates.



Note the `id` in the output to use the check in a [device posture policy](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/#3-build-a-device-posture-policy).

Next, go to **Insights** > **Logs** > **Posture logs** and verify that the Carbon Black check is returning the expected results.

[PreviousApplication check](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/application-check/)[NextClient certificate](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/client-certificate/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/reusable-components/posture-checks/client-checks/carbon-black.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
