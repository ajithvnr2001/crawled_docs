---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-infrastructure-ssh-allowed-actions/
title: Restrict SSH sessions to specific actions with Access for Infrastructure (beta) \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.647784+00:00
---

# Restrict SSH sessions to specific actions with Access for Infrastructure (beta) · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-infrastructure-ssh-allowed-actions/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Restrict SSH sessions to specific actions with Access for Infrastructure (beta)

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Choose which actions users can perform on your SSH servers with [Access for Infrastructure](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/). Previously, every user who could connect with SSH received an interactive shell, remote command execution, and SFTP. Now, you can choose from interactive shell, remote command execution, SFTP, and port forwarding.

![Allowed SSH actions in the Connection context of an infrastructure policy, with interactive shell and remote command execution turned on](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1840,height=1202,format=webp/_astro/infrastructure-ssh-allowed-actions.Cvo-8Pgj.png)

Allowed SSH actions are configured per policy, so different user groups can get different permissions on the same targets. For each policy, you can independently allow:

  * **Interactive shell** — Users can open a terminal on the target.
  * **Remote command execution** — Users can run a single command without a terminal, such as `ssh <target> 'ls -la'`. Automation tools like Ansible use this action.
  * **SFTP** — Users can upload and download files with SSH File Transfer Protocol (SFTP). On OpenSSH 9.0 and later, this action also controls `scp`.
  * **Port forwarding** — Users can reach other hosts and ports through the target. SSH command logs and Logpush record the destination host and port of each forward. This action covers: 
    * **Local forwarding** (`ssh -L`) — Forwards a port on the user's device to a host and port that the target can reach.
    * **Dynamic forwarding** (`ssh -D`) — Turns the connection into a SOCKS proxy, so the user can reach many destinations through one forward.
    * **Standard I/O forwarding** (`ssh -W`) — Connects the user's SSH client directly to a host and port that the target can reach.



New policies created in the dashboard allow interactive shell and remote command execution. Existing policies keep their current behavior until you change them. When a user matches multiple policies, they can perform any action that a matching policy allows.

This feature is in beta and available on all Zero Trust plans. For more information, refer to [Allowed SSH actions](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-infrastructure-access/#allowed-ssh-actions).
