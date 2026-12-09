---
url: https://developers.cloudflare.com/changelog/post/2026-12-08-shell-without-ssh-keys/
title: Open a shell in a container from the Cloudflare CLI or Wrangler without SSH keys \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:12.142186+00:00
---

# Open a shell in a container from the Cloudflare CLI or Wrangler without SSH keys · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-08-shell-without-ssh-keys/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 8, 2026

## Open a shell in a container from the Cloudflare CLI or Wrangler without SSH keys

[Containers](https://developers.cloudflare.com/containers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[`cf containers ssh`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#cf-containers-ssh) in the [Cloudflare CLI](https://developers.cloudflare.com/cf/) and [`wrangler containers ssh`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#containers-ssh) now open a shell in a running Container without SSH keys. You no longer need to add a public key to `authorizedKeys` (`authorized_keys` in Wrangler) or install OpenSSH locally. This works for Containers that use the [`durable_object` scheduling policy](https://developers.cloudflare.com/containers/configuration/scheduling-policy/).
    
    
    cf containers ssh <INSTANCE_ID>

To run a command, pass it after `--`. `cf` and Wrangler allocate a terminal when their standard input and standard output are terminals. They exit with the exit code of the remote command.
    
    
    cf containers ssh <INSTANCE_ID> -- ls /

Containers in a jurisdiction and Containers that use the `default` scheduling policy keep the [OpenSSH connection](https://developers.cloudflare.com/containers/guides/ssh/#connect-with-openssh), which needs SSH keys. Port forwarding and SFTP need OpenSSH with `cf` or Wrangler as the `ProxyCommand`.

For more information, refer to [SSH](https://developers.cloudflare.com/containers/guides/ssh/).
