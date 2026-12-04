---
url: https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/
title: Tunnel tokens \u00b7 Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:50.930808+00:00
---

# Tunnel tokens · Cloudflare Docs

> Source: https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)
  3. /Reference
  4. /Tunnel tokens



# Tunnel tokens

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGet the tokenRotate a token

A remotely-managed tunnel only requires a token to run. Anyone with the token can run the tunnel.

## Get the token

To get the token for a remotely-managed tunnel:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Networking** > **Tunnels**.

[ Go to **Tunnels** ↗ ](https://dash.cloudflare.com/?to=/:account/tunnels)
  2. Select your tunnel.

  3. On the **Overview** tab, go to the **Tunnel token** card. The token is masked by default.

  4. Copy the token. You can also reveal it to view the `eyJ...` string.



    
    
    cf tunnels token get <TUNNEL_ID> | jq -r '.'

To find the tunnel ID, run `cf tunnels list --tun-types cfd_tunnel --is-deleted false`.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Cloudflare One Connectors Write`
  * `Cloudflare One Connector: cloudflared Write`
  * `Cloudflare Tunnel Write`

Get a Cloudflare Tunnel tokenbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/token" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

## Rotate a token

Rotate tokens regularly to reduce the risk of compromise. For tunnels with multiple [replicas](https://developers.cloudflare.com/tunnel/configuration/#replicas-and-high-availability), rotate outside working hours and update replicas in batches.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Networking** > **Tunnels**.

[ Go to **Tunnels** ↗ ](https://dash.cloudflare.com/?to=/:account/tunnels)
  2. Select your tunnel.

  3. On the **Overview** tab, in the **Tunnel token** card, select **Rotate token**.

  4. Select **Rotate token** to confirm, then copy the new token from the dialog.

After rotating the token, `cloudflared` cannot establish new connections with the old token. Replicas that are already connected stay active until they restart or are disconnected.

  5. On each replica, reinstall the `cloudflared` service using the new token:
         
         sudo cloudflared service uninstall
         sudo cloudflared service install <NEW_TOKEN>




Rotate a compromised token

If your tunnel token is compromised, rotate the token and disconnect every replica at the same time. Traffic through the tunnel stops until you reinstall your replicas with the new token.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Networking** > **Tunnels**.

[ Go to **Tunnels** ↗ ](https://dash.cloudflare.com/?to=/:account/tunnels)
  2. Select your tunnel.

  3. On the **Overview** tab, in the **Tunnel token** card, select **Rotate token**.

  4. Select **Also disconnect existing replicas** , then select **Rotate token** to confirm.

  5. Copy the new token from the dialog, and reinstall the `cloudflared` service on all replicas using the new token.




To do the same with the Cloudflare CLI or the API:

  1. Rotate the token by setting a new tunnel secret:
         
         cf tunnels edit <TUNNEL_ID> --tunnel-secret "$(openssl rand -base64 32)"

  2. Disconnect every replica:
         
         cf tunnels connections cleanup <TUNNEL_ID>

To disconnect a single replica, add `--client-id <CONNECTOR_ID>`.

  3. Get the new token, and reinstall the `cloudflared` service on all replicas using the new token:
         
         cf tunnels token get <TUNNEL_ID> | jq -r '.'




[Rotate the token](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/remote-tunnel-permissions/#rotate-a-token-without-service-disruption), then disconnect every replica:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Cloudflare One Connectors Write`
  * `Cloudflare One Connector: cloudflared Write`
  * `Cloudflare Tunnel Write`

Clean up Cloudflare Tunnel connectionsbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/connections" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

To disconnect replicas without rotating the token, refer to [Disconnect replicas](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/remote-tunnel-permissions/#disconnect-replicas).

[PreviousOrigin parameters](https://developers.cloudflare.com/tunnel/reference/origin-parameters/)[NextObservability](https://developers.cloudflare.com/tunnel/observability/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/tunnel/reference/tunnel-tokens.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
