---
url: https://developers.cloudflare.com/hyperdrive/concepts/connection-pooling/
title: Connection pooling \u00b7 Cloudflare Hyperdrive docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:47.838675+00:00
---

# Connection pooling · Cloudflare Hyperdrive docs

> Source: https://developers.cloudflare.com/hyperdrive/concepts/connection-pooling/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
  3. /Concepts
  4. /Connection pooling



# Connection pooling

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow Hyperdrive pools database connectionsRestart the connection poolPooling modeBest practicesNext steps

Hyperdrive maintains a pool of connections to your database. These are optimally placed to minimize the latency for your applications. You can configure the amount of connections your Hyperdrive configuration uses to connect to your origin database. This enables you to right-size your connection pool based on your database capacity and application requirements.

For instance, if your Worker makes many queries to your database (which cannot be resolved by Hyperdrive's caching), you may want to allow Hyperdrive to make more connections to your database. Conversely, if your Worker makes few queries that actually need to reach your database or if your database allows a small number of database connections, you can reduce the amount of connections Hyperdrive will make to your database.

All configurations have a minimum of 5 connections, and with a maximum depending on your Workers plan. Refer to the [limits](https://developers.cloudflare.com/hyperdrive/platform/limits/) for details.

## How Hyperdrive pools database connections

Hyperdrive will automatically scale the amount of database connections held open by Hyperdrive depending on your traffic and the amount of load that is put on your database.

The `max_size` parameter acts as a soft limit - Hyperdrive may temporarily create additional connections during network issues or high traffic periods to ensure high availability and resiliency.

## Restart the connection pool

Hyperdrive manages the connection pool for you, including automatic detection and recovery from most database failovers. In rare cases, you may need to restart the pool manually as a break-glass action — for example, after a database failover where Hyperdrive has not yet cycled its connections to the new primary.

To restart from the Cloudflare dashboard, select your Hyperdrive configuration, go to the **Settings** tab, and select **Restart** under **Danger zone**.

To restart from the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), run [`cf hyperdrive restart`](https://developers.cloudflare.com/hyperdrive/reference/cli-commands/#cf-hyperdrive-restart):
    
    
    cf hyperdrive restart <HYPERDRIVE_ID>

Restarting requires the [**Hyperdrive Admin** role](https://developers.cloudflare.com/fundamentals/manage-members/roles/).

Restarting drains the existing connection pool and forces Hyperdrive to establish new connections to your origin database. After a restart, the **Settings** tab shows when the configuration was last manually restarted.

Caution

Restarting drops all active connections in the pool and forces them to be re-established. In-flight queries may see brief errors while the pool rebuilds.

## Pooling mode

The Hyperdrive connection pooler operates in transaction mode, where the client that executes the query communicates through a single connection for the duration of a transaction. When that transaction has completed, the connection is returned to the pool.

Hyperdrive supports [`SET` statements ↗︎](https://www.postgresql.org/docs/current/sql-set.html) for the duration of a transaction or a query. For instance, if you manually create a transaction with `BEGIN`/`COMMIT`, `SET` statements within the transaction will take effect. Moreover, a query that includes a `SET` command (`SET X; SELECT foo FROM bar;`) will also apply the `SET` command. When a connection is returned to the pool, the connection is `RESET` such that the `SET` commands will not take effect on subsequent queries.

This implies that a single Worker invocation may obtain multiple connections to perform its database operations and may need to `SET` any configurations for every query or transaction. It is not recommended to wrap multiple database operations with a single transaction to maintain the `SET` state. Doing so will affect the performance and scaling of Hyperdrive, as the connection cannot be reused by other Worker isolates for the duration of the transaction.

Hyperdrive supports the transaction-level advisory lock functions [`pg_advisory_xact_lock` ↗︎](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS), `pg_advisory_xact_lock_shared`, `pg_try_advisory_xact_lock`, and `pg_try_advisory_xact_lock_shared`, including their two-key (`integer`, `integer`) overloads. These locks are released when the transaction ends, before the connection is returned to the pool, so they behave consistently when you wrap them in an explicit transaction with `BEGIN`/`COMMIT`.

Hyperdrive does not support session-level advisory lock functions (`pg_advisory_lock`, `pg_advisory_lock_shared`, `pg_try_advisory_lock`, and `pg_try_advisory_lock_shared`) because it uses transaction pooling. A session-level lock can remain held by a pooled connection after your client disconnects, blocking other clients until the lock is explicitly released or the database connection closes. Use transaction-level advisory locks within an explicit transaction instead.

Hyperdrive supports named prepared statements as implemented in the `postgres.js` and `node-postgres` drivers. Named prepared statements in other drivers may have worse performance or may not be supported.

## Best practices

You can configure connection counts using the Cloudflare dashboard or the Cloudflare API. Consider the following best practices to determine the right limit for your use-case:

  * **Start conservatively** : Begin with a lower connection count and increase as needed based on your application's performance.
  * **Monitor database metrics** : Watch your database's connection usage and performance metrics to optimize the connection count.
  * **Consider database limits** : Ensure your configured connection count doesn't exceed your database's maximum connection limit.
  * **Account for multiple configurations** : If you have multiple Hyperdrive configurations connecting to the same database, consider the total connection count across all configurations.



## Next steps

  * Learn more about [How Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/).
  * Review [Hyperdrive limits](https://developers.cloudflare.com/hyperdrive/platform/limits/) for your Workers plan.
  * Learn how to [Connect to PostgreSQL](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/) from Hyperdrive.



[PreviousQuery caching](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/)[NextConnect to a private database using Workers VPC (Recommended)](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/hyperdrive/concepts/connection-pooling.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
