---
url: https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment/
title: Manual deployment \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-05T10:23:32.937231+00:00
---

# Manual deployment · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Team and resources[Devices](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/)[Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/)

  4. /[Deploy](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/)
  5. /Manual deployment



# Manual deployment

Last updated Dec 4, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesWindows, macOS, and Linux Enroll using the GUI Enroll using the CLIiOS, Android, and ChromeOS Enroll manually Enroll using a URLVirtual machines

If you plan to direct your users to manually download and configure the Cloudflare One Client (formerly WARP), users will need to connect the client to your organization's Cloudflare Zero Trust instance.

## Prerequisites

  * Complete [Zero Trust organization setup](https://developers.cloudflare.com/cloudflare-one/setup/#2-create-a-zero-trust-organization), including subscription activation.
  * [Set device enrollment permissions](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/device-enrollment/) to specify which users can connect.



## Windows, macOS, and Linux

### Enroll using the GUI

To enroll your device using the client GUI:

  1. [Download](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/) and install the Cloudflare One Client.

  2. Launch the Cloudflare One Client.

  3. On the **What would you like to use the Cloudflare One Client for?** screen, select **Zero Trust security**.

  4. Enter your team name.

  5. Complete the authentication steps required by your organization.

Once authenticated, you will see a Success page and a dialog prompting you to open the Cloudflare One Client.

  6. Select **Open the Cloudflare One Client** to complete the registration.




  7. [Download](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/) and install the Cloudflare One Client.

  8. Launch the Cloudflare One Client.

  9. Select the Cloudflare logo in the menu bar.

  10. Select the gear icon.

  11. Go to **Preferences** > **Account**.

  12. Select **Login with Cloudflare Zero Trust**.

  13. Enter your team name.

  14. Complete the authentication steps required by your organization.

Once authenticated, you will see a Success page and a dialog prompting you to open the Cloudflare One Client.

  15. Select **Open Cloudflare WARP.app** to complete the registration.




The device is now protected by your organization's Zero Trust policies.

### Enroll using the CLI

To enroll your device using the terminal:

  1. [Download](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/linux-package-repository/) and install the Cloudflare One Client package.

  2. Open a terminal window. Ensure that you are logged into the terminal as the current user and not as root.

  3. (Optional) Validate your organization's team name:
         
         curl --fail --silent --show-error \
           "https://<YOUR_TEAM_NAME>.cloudflareaccess.com/cdn-cgi/access/certs" \
           > /dev/null
         
         Invoke-WebRequest -UseBasicParsing "https://<YOUR_TEAM_NAME>.cloudflareaccess.com/cdn-cgi/access/certs" | Out-Null

A successful request confirms that the team domain exists and is reachable. It does not confirm enrollment eligibility. Compare the value with the team name in your Zero Trust settings.

  4. Enroll into Cloudflare Zero Trust using your team name:
         
         warp-cli registration new <your-team-name>

  5. In the browser window that opens, complete the authentication steps required by your organization.

Once authenticated, you will see a success page and a dialog prompting you to open a link.

  6. Select **Open Link**.

  7. Verify the registration in the terminal:
         
         warp-cli registration show

Troubleshoot missing registration

The `warp-cli registration new` success message does not prove that organization enrollment completed. If the browser reports an invalid enrollment request while the CLI reports success, treat the enrollment as failed. Inspect the enrollment endpoint HTTP response in browser developer tools. You can also collect [diagnostic logs](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/troubleshooting/diagnostic-logs/) with `warp-diag`.

Do not open the bare `https://<YOUR_TEAM_NAME>.cloudflareaccess.com/warp` URL as a fallback. It does not contain the active enrollment session. If the registration continues to be missing, manually copy the authentication token from the browser to the Cloudflare One Client:

     1. On the success page, right-click and select **View Page Source**.

     2. Find the HTML metadata tag that contains the token. For example, `<meta http-equiv="refresh" content"=0;url=com.cloudflare.warp://<your-team-name>.cloudflareaccess.com/auth?token=yeooilknmasdlfnlnsadfojDSFJndf_kjnasdf..." />`

     3. Copy the URL field: `com.cloudflare.warp://<your-team-name>.cloudflareaccess.com/auth?token=<your-token>`

     4. In the terminal, run the following command using the URL obtained in the previous step.
            
            warp-cli registration token "com.cloudflare.warp://<your-team-name>.cloudflareaccess.com/auth?token=<your-token>"

If you get a `401` error, then the token has expired. Generate a new one by refreshing the web page and quickly grab the new token from the page source.

  8. If you did not configure the client to [auto-connect](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/settings/#auto-connect), manually connect:
         
         warp-cli connect

  9. If the device profile routes `www.cloudflare.com` through WARP, verify the data path:
         
         curl --silent https://www.cloudflare.com/cdn-cgi/trace | grep '^warp=on$'
         
         if (-not (curl.exe --silent https://www.cloudflare.com/cdn-cgi/trace | Select-String '^warp=on$')) { exit 1 }

In Include mode, expect `warp=off` for destinations that are not in the include list. Test an included destination instead. In DNS-only mode, use the registration output from step 7 to verify enrollment. DNS-only mode cannot carry network traffic.




The device is now protected by your organization's Zero Trust policies. For more information on all available commands, run `warp-cli --help`.

## iOS, Android, and ChromeOS

### Enroll manually

  1. [Download](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/) and install the Cloudflare One Agent app.
  2. Launch the Cloudflare One Agent app.
  3. Select **Next**.
  4. Review the privacy policy and select **Accept**.
  5. Enter your team name.
  6. Complete the authentication steps required by your organization.
  7. After authenticating, select **Install VPN Profile**.
  8. In the **Connection request** popup window, select **OK**.
  9. If you did not enable [auto-connect ↗︎](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/settings/#auto-connect), manually turn on the switch to **Connected**.



The device is now protected by your organization's Zero Trust policies.

### Enroll using a URL

Feature availability

System | Availability | Minimum client version  
---|---|---  
Windows | ❌ |   
macOS | ❌ |   
Linux | ❌ |   
iOS | ✅ | 1.10  
Android | ✅ | 2.4  
ChromeOS | ✅ | 2.4  
  
Administrators can provide users with a custom login URL that automatically fills in your organization's team name during device enrollment. Using a URL reduces the potential for error that comes with manual entry of the team name.

The Cloudflare One Client supports URLs accessed through a direct link or with a URL handler such as a QR code. Direct links are currently only supported in Safari and Firefox. If your default browser is Chrome (or another unsupported browser), we recommend embedding the link in a QR code.

#### Generate a login URL

To generate a URL for device enrollment:

  1. Copy the following link, replacing `<your-team-name>` with your Zero Trust team name:
         
         cf1app://oneapp.cloudflare.com/team?name=<your-team-name>

  2. (Optional) Use any QR code generator to embed the link in a QR code.

  3. Distribute the link or QR code to users.




#### Use the login URL

To enroll a device using a login URL:

  1. [Download](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/) and install the Cloudflare One Agent app.

  2. Go to the login URL provided by your account administrator. To use a QR code, open the QR scanner app on your device and scan the QR code.

The Cloudflare One Agent app will open and start the onboarding flow.

Note

If the device is already enrolled in the account associated with this URL, Cloudflare One agent will bypass onboarding and show the **Connected** switch.

  3. To complete the onboarding flow:

a. Review the privacy policy and select **Accept**.

b. On the **Enter team name** screen, confirm that the pre-populated team name matches your organization.

`Already Authenticated` error

If Cloudflare One Agent is logged in using another team name, you must first log out of that account. Go to **Settings** > **Account** to log out, and then retry the QR code or login link.

c. Complete the authentication steps required by your organization.

d. After authenticating, select **Install VPN Profile**.

e. In the **Connection request** popup window, select **OK**.

  4. If you did not enable [auto-connect](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/settings/#auto-connect), manually turn on the switch to **Connected**.




The device is now protected by your organization's Zero Trust policies.

## Virtual machines

By default, virtual machines (VMs) are subject to the device client settings of the host. If you want to deploy a separate instance of the Cloudflare One Client in a VM, you must configure the VM to operate in bridged networking mode.

[PreviousHardware-backed registration](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/mdm-deployment/hardware-backed-registration/)[NextDevice enrollment permissions](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/device-enrollment/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
