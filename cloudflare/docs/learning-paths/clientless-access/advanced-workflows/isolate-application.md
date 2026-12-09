---
url: https://developers.cloudflare.com/learning-paths/clientless-access/advanced-workflows/isolate-application/
title: Isolate Access applications \u00b7 Cloudflare Learning Paths
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:33.552171+00:00
---

# Isolate Access applications · Cloudflare Learning Paths

> Source: https://developers.cloudflare.com/learning-paths/clientless-access/advanced-workflows/isolate-application/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Learning Paths](https://developers.cloudflare.com/learning-paths/)
  3. /…

Clientless Access

  4. /[Advanced workflows](https://developers.cloudflare.com/learning-paths/clientless-access/advanced-workflows/)
  5. /Isolate Access applications



# Isolate Access applications

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesEnable Browser IsolationExample Access policiesExample HTTP policies Disable file downloads in isolated browser Block file downloads of sensitive data

Note

Requires the Browser Isolation add-on.

[Cloudflare Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/) integrates with your web-delivered Access applications to protect sensitive applications from data loss. You can build Access policies that require certain users to access your application exclusively through Browser Isolation, while other users matching different policies continue to access the application directly. For example, you may wish to layer on additional security measures for third-party contractors or other users without a corporate device.

Cloudflare sends all isolated traffic through our Secure Web Gateway inspection engine, which allows you to apply [Gateway HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/) such as:

  * Restrict specific actions and HTTP request methods.
  * Inspect the request body to match against [Data Loss Prevention](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/) (DLP) profiles with as much specificity and control as if the user had deployed an endpoint agent.
  * Control users ability to cut and paste, upload and download files, or print while in an isolated session.



## Prerequisites

Your browser must [allow third-party cookies](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/#allow-third-party-cookies-in-the-browser) on the application domain.

## Enable Browser Isolation

  1. In [Cloudflare One ↗︎](https://one.dash.cloudflare.com/), go to **Browser isolation** > **Browser isolation settings**.

  2. Turn on **Allow users to open a remote browser without the device client**.

To turn on this setting with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/), run [`cf zero-trust gateway configurations edit`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-configurations-edit). This command replaces the whole `browser_isolation` settings group, so pass the current value of `settings.browser_isolation.non_identity_enabled` from `cf zero-trust gateway configurations get` to keep it:
         
         cf zero-trust gateway configurations edit \
           --settings-browser-isolation-url-browser-isolation-enabled true \
           --settings-browser-isolation-non-identity-enabled <CURRENT_VALUE>



  3. Go to **Access controls** > **Applications**.
  4. Choose a [self-hosted application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) and select **Edit**.
  5. Go to **Policies**.
  6. Choose an [Allow policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) and select **Edit**.
  7. Under **Additional settings** , turn on **Isolate application**.
  8. Save the policy.



Browser Isolation is now enabled for users who match this policy. After the user logs into Access, the application will launch in a remote browser. To confirm that the application is isolated, refer to [Check if a web page is isolated](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/#3-check-if-a-web-page-is-isolated).

You can optionally add another Allow policy for users on managed devices who do not require isolation.

## Example Access policies

In the following example, Policy 1 allows employees on corporate devices to access the application directly. Users who do not match Policy 1, such as employees and contractors on unmanaged devices, will load the application in an isolated browser.
    
    
    flowchart LR
    accTitle: Access policies for a private web application
    A[Full-time employee]-->policy1-->D
    B[Contractor]-->policy2-->E
    subgraph C[Access application]
      policy1["Policy 1:
      Allow employees
      who pass device posture checks"]
      policy2["Policy 2:
      Allow and isolate contractors"]
    end
    D[Normal browsing]
    E["Isolated browsing
    with HTTP policies applied"]
    

**Policy 1: Allow employees who pass device posture checks**

Action | Rule type | Selector | Value  
---|---|---|---  
Allow | Include | Emails ending in | `@team.com`  
| Require | [Device Posture - Serial Number List](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/corp-device/) | `Corporate serial numbers`  
  
Additional settings | Status  
---|---  
Isolate application | Disabled  
      
    
    curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps/$APP_UUID/policies \
    --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --header "Content-Type: application/json" \
    --data '{
      "decision": "allow",
      "name": "Allow employees who pass device posture checks",
      "include": [
        {
          "email_domain": {
            "domain": "team.com"
          }
        }
      ],
      "exclude": [],
      "require": [
        {
          "device_posture": {
            "integration_uid": "<SERIAL_NUMBER_LIST_UUID>"
          }
        }
      ],
      "precedence": 1
    }'

To create a list of serial numbers, refer to [Create Zero Trust list](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/lists/methods/create/).

**Policy 2: Allow and isolate contractors**

Action | Rule type | Selector | Value  
---|---|---|---  
Allow | Include | Emails ending in | `@team.com`, `@contractors.com`  
  
Additional settings | Status  
---|---  
Isolate application | Enabled  
      
    
    curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps/$APP_UUID/policies \
    --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --header "Content-Type: application/json" \
    --data '{
      "decision": "allow",
      "name": "Allow and isolate contractors",
      "include": [
        {
          "email_domain": {
            "domain": "team.com"
          }
        },
        {
          "email_domain": {
            "domain": "contractors.com"
          }
        }
      ],
      "exclude": [],
      "require": [],
      "precedence": 2,
      "isolation_required": true
    }'

## Example HTTP policies

### Disable file downloads in isolated browser

Prevents users on unmanaged devices from downloading any files from your private application. Use [Device Serial Number](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/) with a reusable serial number list. Clientless sessions without device context have no serial number and match the **not in list** condition.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Host | in | `internal.site.com` | And | Isolate  
Device Serial Number | not in list | `Corporate serial numbers` |  |   
  
Policy settings | Status  
---|---  
Disable file downloads | Enabled  
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Disable file downloads in isolated browser",
    		"action": "isolate",
    		"precedence": 14002,
    		"enabled": true,
    		"filters": [
    				"http"
    		],
    		"traffic": "http.request.host == \"internal.site.com\"",
    		"identity": "not(device.serial_number in $<SERIAL_NUMBER_LIST_UUID>)",
    		"rule_settings": {
    				"biso_admin_controls": {
    						"dcp": false,
    						"dcr": false,
    						"dd": true,
    						"dk": false,
    						"dp": false,
    						"du": false
    				}
    		}
    	}'

To create a list of serial numbers, refer to [Create Zero Trust list](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/lists/methods/create/).

### Block file downloads of sensitive data

Note

Requires Data Loss Prevention add-on.

Block users on unmanaged devices from downloading files that contain credit card numbers. This logic requires two policies:

  * **Policy 1:[Disable file downloads in isolated browser](https://developers.cloudflare.com/learning-paths/clientless-access/advanced-workflows/isolate-application/#disable-file-downloads-in-isolated-browser)**
  * **Policy 2: Block credit card numbers**



Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Host | in | `internal.site.com` | And | Block  
[DLP Profile](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/dlp-profiles/) | in | _Financial Information_ | And |   
Device Serial Number | not in list | _Corporate serial numbers_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block credit card numbers",
    		"action": "block",
    		"precedence": 14003,
    		"enabled": true,
    		"filters": [
    				"http"
    		],
    		"traffic": "http.request.host == \"internal.site.com\" and any(dlp.profiles[*] in {\"<DLP_PROFILE_UUID>\"})",
    		"identity": "not(device.serial_number in $<SERIAL_NUMBER_LIST_UUID>)"
    	}'

To configure a DLP profile, refer to [Update predefined profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/dlp/subresources/profiles/subresources/predefined/methods/update/) or [Create custom profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/dlp/subresources/profiles/subresources/custom/methods/create/).

[PreviousExternal Evaluation rules](https://developers.cloudflare.com/learning-paths/clientless-access/advanced-workflows/external-evaluation/)[NextOverview](https://developers.cloudflare.com/learning-paths/clientless-access/alternative-onramps/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/learning-paths/clientless-access/advanced-workflows/isolate-application.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
