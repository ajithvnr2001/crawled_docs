---
url: https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/microsoft/
title: Microsoft Endpoint Manager \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:23.930413+00:00
---

# Microsoft Endpoint Manager · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/microsoft/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Service providers](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/)
  5. /Microsoft Endpoint Manager



# Microsoft Endpoint Manager

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Obtain Microsoft Graph settings2\. Add Intune as a service provider3\. Configure the posture checkDevice posture attributes

Cloudflare One can integrate with Microsoft to require that users connect to certain applications from managed devices. This service-to-service posture check uses the Cloudflare One Client to read endpoint data from Microsoft. Devices are identified by their serial numbers. If multiple devices have the same serial number, Cloudflare cannot accurately match a device with a third-party provider device. You must ensure that each of your devices has a unique serial number.

## Prerequisites

Device posture with Microsoft Endpoint Manager requires:

  * An Intune license
  * Microsoft Endpoint Manager is managing the device.
  * Cloudflare One Client is [deployed](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/) on the device. For a list of supported modes and operating systems, refer to [Service providers](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/).




Note

Linux devices are not supported. Microsoft Intune does not collect hardware details, including serial numbers, for Linux devices. Cloudflare matches devices using serial numbers, so posture checks return empty results for Linux.

Refer to Microsoft's [device details ↗︎](https://learn.microsoft.com/en-us/intune/device-management/inventory-and-status/device-details) documentation.

## 1\. Obtain Microsoft Graph settings

The following values are required:

  * Client secret
  * Application (client) ID
  * Direct (tenant) ID



To retrieve those values:

  1. Log in to your Microsoft Dashboard.
  2. Go to **App Registrations** and select **New Registrations**.
  3. Copy the `Application (client) ID` value to a safe place. This will be your Client ID.
  4. Copy the `Directory (tenant) ID` value to a safe place. This will be your Customer ID.
  5. Go to **Certificates & Secrets** and select **New client secret**.
  6. Fill in a description and how long the secret should be valid.
  7. After completing the form, immediately copy the resulting secret. This will be your Client Secret.
  8. Go to **API Permissions** and select **Add permission**.
  9. Select **Microsoft Graph**.
  10. Select **Application permissions**.
  11. Add `DeviceManagementManagedDevices.Read.All`.
  12. If the permission status shows **Not granted** , select **Grant admin consent**.



## 2\. Add Intune as a service provider

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Service providers**.
  2. Select **Add new**.
  3. Select **Microsoft Endpoint Manager**.
  4. Enter any name for the provider. This name will be used throughout the dashboard to reference this connection.


  5. Enter the **Client ID** , **Client secret** and **Customer ID** as you noted down above.
  6. Select a **Polling frequency** for how often Cloudflare One should query Microsoft Graph API for information.
  7. Select **Test and save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

  1. Save the client secret to a file named `client-secret.txt` so the value does not appear in your shell history. `cf` sends the file contents exactly, so make sure the file does not end with a newline. Then add the service provider with [`cf zero-trust devices posture integrations create`](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cli-commands/#cf-zero-trust-devices-posture-integrations-create):
         
         cf zero-trust devices posture integrations create \
           --name "Microsoft Intune" \
           --type intune \
           --integration-config-client-id "<CLIENT_ID>" \
           --integration-config-client-secret="$(cat client-secret.txt)" \
           --integration-config-customer-id "<CUSTOMER_ID>" \
           --interval 1h
         rm client-secret.txt

     * `--integration-config-client-id`: The Application (client) ID.
     * `--integration-config-client-secret`: The client secret, read from `client-secret.txt`.
     * `--integration-config-customer-id`: The Directory (tenant) ID.
     * `--interval`: The **Polling frequency** , in minutes (`m`) or hours (`h`), for example `30m` or `1h`.
  2. Note the `id` in the output. `create` tests the credentials before it saves the integration, and returns an error if Cloudflare cannot reach the service provider.




## 3\. Configure the posture check

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Reusable components** > **Posture checks** > **Service provider checks**.
  2. Select **Add a check**.
  3. Select the Microsoft Endpoint Manager provider.
  4. Enter any name for the posture check.
  5. Configure the attributes required for the device to pass the posture check.
  6. Select **Save**.
  7. To test, go to **Insight** > **Logs** > **Posture logs** and verify that the service provider posture check is returning the expected results.



You can now use this posture check in a [device posture policy](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/#3-build-a-device-posture-policy).

## Device posture attributes

The Microsoft Endpoint Manager device posture check relies on information from the Microsoft Graph API. Refer to Microsoft's [ComplianceState ↗︎](https://docs.microsoft.com/en-us/graph/api/resources/intune-devices-compliancestate?view=graph-rest-1.0) and [List managedDevices ↗︎](https://docs.microsoft.com/en-us/graph/api/intune-devices-manageddevice-list?view=graph-rest-1.0) documentation for a list of properties returned by the API.

To learn more about how to control ComplianceState, refer to Microsoft's [compliance policies guide ↗︎](https://docs.microsoft.com/en-us/mem/intune/protect/device-compliance-get-started).

[PreviousKolide](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/kolide/)[NextSentinelOne](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/sentinelone/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/service-providers/microsoft.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
