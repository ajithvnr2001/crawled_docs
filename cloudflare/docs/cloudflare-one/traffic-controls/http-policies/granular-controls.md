---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/granular-controls/
title: Application Granular Controls \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:08.944597+00:00
---

# Application Granular Controls · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/granular-controls/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)

  4. /[HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/)
  5. /Application Granular Controls



# Application Granular Controls

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesCreate a policy with Application Granular ControlsControl definitions Application Controls Operations DLP payloadsApplication APIsCompatible applications

With Application Granular Controls, you can create [Gateway HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/) to control specific user actions within supported SaaS applications. This allows you to give users access to an application while restricting the actions that they can take within the application.

## Prerequisites

To use Application Granular Controls, you must:

  * Install a [Cloudflare certificate](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/user-side-certificates/) or a [custom certificate](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/user-side-certificates/custom-certificate/) on your users' devices.
  * Turn on [TLS decryption](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tls-decryption/).
  * Turn on the [Gateway proxy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy/#turn-on-the-gateway-proxy).
  * (Optional) If an application uses HTTP/3, turn on the [Gateway proxy for UDP traffic](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/http3/#enable-http3-inspection).
  * (Optional) To turn on [AI prompt logging](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/dlp-policies/logging-options/#log-generative-ai-prompt-content), create a [DLP payload encryption public key](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/dlp-policies/logging-options/#set-a-dlp-payload-encryption-public-key).



## Create a policy with Application Granular Controls

To create a Gateway HTTP policy with Application Granular Controls:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Traffic controls** > **Firewall policies** > **HTTP**.

  2. Select **Add a policy**.

  3. Name the policy.

  4. Under **Traffic** , build a logical expression that defines the traffic you want to allow or block. Because granular controls are specific to each application, you must use the _Application_ selector with the _is_ operator.

  5. In **Value** , select your desired application.

  6. In **Controls** , choose one or more Application Controls or individual Operations. For example, you can create a policy to block file uploads to ChatGPT:

Selector | Operator | Value | Controls | Action  
---|---|---|---|---  
Application | is | _ChatGPT_ | _Upload_ | Block  
  
  7. Select **Create policy**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Create the policy with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create). For example, you can create a policy to block file uploads to ChatGPT:
    
    
    cf zero-trust gateway rules create \
      --name "Block ChatGPT uploads" \
      --description "Block file uploads to ChatGPT while allowing other usage" \
      --enabled true \
      --action block \
      --filters http \
      --traffic 'any(app.ids[*] == 1199) and any(app_control.controls[*] in {1653})'

  * `app.ids`: The application ID. To find application IDs, run [`cf zero-trust gateway app-types list`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-app-types-list).
  * `app_control.controls`: The IDs of the Application Controls or Operations to match.
  * `--enabled true`: Turns on the policy. `cf` creates policies turned off unless you pass this flag.



Note

`cf` does not yet support listing Application Controls and Operations IDs. Use the dashboard to find them.

Use the [Create a Zero Trust Gateway rule](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/rules/methods/create/) endpoint to create a policy. For example, you can create a policy to block file uploads to ChatGPT:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block ChatGPT uploads",
    		"description": "Block file uploads to ChatGPT while allowing other usage",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"http"
    		],
    		"traffic": "any(app.ids[*] == 1199) and any(app_control.controls[*] in {1653})",
    		"identity": "",
    		"device_posture": ""
    	}'

For more information, refer to [HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/).

## Control definitions

Gateway defines Application Granular Controls at different levels of granularity, including Application Controls and Operations.

### Application Controls

Application Controls are pre-defined controls that represent user intent, such as uploads or downloads. Cloudflare organizes sets of related operations into Application Controls for each supported application. Use Application Controls when a pre-defined grouping matches your intent.

### Operations

Operations are the individual API-level actions that an application uses. Use Operations for more fine-grained control than Application Controls provide — for example, blocking only certain types of downloads or blocking comments where no Application Control exists. Because each SaaS application uses a unique set of operations with its own scope and behaviors, operation-level controls may require analysis for each use case.

Cloudflare provides Operations based on the available APIs for an application. For more information on how Operations map to Application Controls, refer to Compatible applications.

#### Operation Groups

Operation Groups are groupings of operations defined by the application vendor. Operation Groups are typically based on a categorization of the different functional areas of the application, such as signature requests, or the entities that the application defines, such as files or folders. These definitions vary by application. Gateway groups operations into these operation groups to match the operations with the corresponding vendor API documentation.

### DLP payloads

You can use Application Granular Controls with [Data Loss Prevention (DLP)](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/) for operations that contain scannable content. This includes operations that contain the content of uploaded or downloaded files or AI prompts. For example, when a user performs a file upload, a sequence of API operations may result, such as setting up the file metadata, uploading the file content, and finalizing the upload. When applying DLP to your Zero Trust traffic, it can be helpful to specifically target an operation that contains file content.

## Application APIs

SaaS applications typically provide multiple APIs to interact with. For each application, Application Granular Controls may support the following API types:

  * Web Application API: These APIs are consumed by the web application that users interact with through their browser.
  * Platform API: These APIs are exposed to users to allow for programmatic interaction with the SaaS application. These are typically used by automations, scripts, or other applications.



Application Controls include Operations of both API types. If both API types are available when creating HTTP policies using Operations, you should select the Operations that align to the API being used, or include both for wider coverage.

## Compatible applications

Application Granular Controls supports the following applications:

Artificial Intelligence

  * ChatGPT
  * Google Gemini
  * Perplexity
  * Claude



File Sharing

  * Box
  * Dropbox
  * Google Drive
  * WeTransfer
  * Hightail
  * ShareFile
  * Smash



[PreviousHTTP/3 inspection](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/http3/)[NextAV scanning](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/antivirus-scanning/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/http-policies/granular-controls.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
