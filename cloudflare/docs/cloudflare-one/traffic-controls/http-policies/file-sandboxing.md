---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/file-sandboxing/
title: File sandboxing \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:09.248872+00:00
---

# File sandboxing · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/file-sandboxing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)

  4. /[HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/)
  5. /File sandboxing



# File sandboxing

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGet startedCreate test policySandbox environmentCompatibility Supported file types Non-scannable files

Note

Available as an add-on to Zero Trust Enterprise plans. For more information, contact your account team.

In addition to [anti-virus (AV) scanning](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/antivirus-scanning/), Gateway can quarantine previously unseen files downloaded by your users into a sandbox and scan them for malware.

When a file download passes AV scanning without a malware detection, Gateway quarantines the file in the sandbox. If the file has not been downloaded before, Gateway monitors the file's behavior and compares it to known malware patterns. During this process, Gateway displays an interstitial page in the user's browser. If the sandbox does not detect malicious activity, Gateway releases the file and downloads it to the user's device. If the sandbox detects malicious activity, Gateway blocks the download. For any subsequent downloads of the same file, Gateway remembers and applies its previous allow/block decision.

Gateway will log any file sandbox decisions in your [HTTP logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/gateway-logs/#http-logs).
    
    
    flowchart TD
        A(["User starts file download"]) --> B["File sent to AV scanner"]
        B --> C["Malicious file detected?"]
        C -- Yes --> D["Download blocked"]
        C -- No --> G["File sent to sandbox"]
        G --> n1["First time file downloaded?"]
        K["Malicious activity detected?"] -- Yes --> N["Download blocked"]
        K -- No --> n3["Download allowed"]
        n2["Interstitial page displayed for user during scan"] --> n4["File activity monitored"]
        n1 -- Yes --> n2
        n4 --> K
        n1 -- No --> K
    
        B@{ shape: subproc}
        C@{ shape: hex}
        D@{ shape: terminal}
        n1@{ shape: hex}
        K@{ shape: hex}
        N@{ shape: terminal}
        n3@{ shape: terminal}
        n2@{ shape: display}
        n4@{ shape: rect}
        style D stroke:#D50000
        style N stroke:#D50000
        style n3 stroke:#00C853
    

## Get started

To begin quarantining downloaded files, turn on file sandboxing:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Traffic controls** > **Traffic settings**.
  2. In **Policy settings** , turn on **Open previously unseen files in a sandbox environment**.
  3. (Optional) To block requests containing non-scannable files, select **Block requests for files that cannot be scanned**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Turn on file sandboxing with [`cf zero-trust gateway configurations edit`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-configurations-edit):
    
    
    cf zero-trust gateway configurations edit \
      --settings-sandbox-enabled true \
      --settings-sandbox-fallback-action block

`--settings-sandbox-fallback-action`: `block` to block requests containing non-scannable files, or `allow` to allow them.

You can now create [Quarantine HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/#quarantine) to determine what files to scan in the sandbox.

## Create test policy

To test if file sandboxing is working, you can create a Quarantine policy that matches the [Cloudflare Sandbox Test ↗︎](https://sandbox.cloudflaredemos.com/):

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Traffic controls** > **Firewall policies** > **HTTP**.

  2. Select **Add a policy**.

  3. Add the following expression:

Selector | Operator | Value | Action  
---|---|---|---  
Host | is | `sandbox.cloudflaredemos.com` | Quarantine  
  
  4. In **Sandbox file types** , select _ZIP Archive (zip)_.

  5. From a device [connected to your Zero Trust organization](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/), open a browser and go to the [Cloudflare Sandbox Test ↗︎](https://sandbox.cloudflaredemos.com/).

  6. Select **Download Test File**.




  1. Create the Quarantine policy with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create):
         
         cf zero-trust gateway rules create \
           --name "Sandbox test" \
           --enabled true \
           --action quarantine \
           --filters http \
           --traffic 'http.request.host == "sandbox.cloudflaredemos.com"' \
           --rule-settings-quarantine-file-types zip

`--rule-settings-quarantine-file-types` sets the **Sandbox file types**. To sandbox more than one file type, separate the values with spaces.

  2. From a device [connected to your Zero Trust organization](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/), open a browser and go to the [Cloudflare Sandbox Test ↗︎](https://sandbox.cloudflaredemos.com/).

  3. Select **Download Test File**.




Gateway will quarantine and scan the file, display an interstitial status page in the browser, then release the file for download.

## Sandbox environment

Gateway executes quarantined files in a sandboxed Windows operating system environment. Using machine learning, the sandbox compares how files of a certain type behave compared to how these files should behave. The sandbox detects file actions down to the kernel level and compares them against a real-time malware database. In addition, Gateway checks the sandbox's network activity for malicious behavior and data exfiltration.

## Compatibility

### Supported file types

File sandboxing supports scanning the following file types:

Supported sandboxing file types

  * `.exe`
  * `.pdf`
  * `.doc`
  * `.docm`
  * `.docx`
  * `.rtf`
  * `.ppt`
  * `.pptx`
  * `.xls`
  * `.xlsm`
  * `.xlsx`
  * `.zip`
  * `.rar`



### Non-scannable files

Gateway cannot scan requests containing the following files:

  * Files larger than 100 MB
  * PGP encrypted files



[PreviousPackage registry security](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/package-registry-security/)[NextModify HTTP request headers in Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tenant-control/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/http-policies/file-sandboxing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
