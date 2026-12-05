---
url: https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/view-results/
title: View test results \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-05T10:23:31.914159+00:00
---

# View test results · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/view-results/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Insights](https://developers.cloudflare.com/cloudflare-one/insights/)[Digital experience](https://developers.cloudflare.com/cloudflare-one/insights/dex/)

  4. /[Synthetic tests](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/)
  5. /View test results



# View test results

Last updated Dec 4, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesView results for all devicesView results for an individual deviceExport DEX application test logsRelated resources

Use the results of a Digital Experience Monitoring (DEX) test to monitor availability and performance for a specific application. DEX stores test results for 7 days on all plans, according to the [log retention policy](https://developers.cloudflare.com/cloudflare-one/insights/logs/#log-retention).

## Prerequisites

  * At least one [test](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/) has been created under **DEX** > **Tests**.
  * Admins must have at least the [Cloudflare Zero Trust Reporting role](https://developers.cloudflare.com/cloudflare-one/roles-permissions/#account-scoped-zero-trust-roles).



## View results for all devices

To view an overview of test results for all devices:

  1. In [Cloudflare One ↗︎](https://one.dash.cloudflare.com/), go to **Insights** > **Digital experience**.
  2. Select the **Tests** tab.
  3. Select a test to view detailed results.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloudflare DEX Read** permission.

  1. List your tests with their average availability and response times:
         
         cf zero-trust dex overview tests list

To show a single test, add `--test-name "<TEST_NAME>"`. To show one type of test, add `--kind http` or `--kind traceroute`. Note the `id` of the test.

  2. Get detailed results for an HTTP test over a time range:
         
         cf zero-trust dex test-results http get <TEST_ID> \
           --from <START_TIME> \
           --to <END_TIME> \
           --interval hour

Replace `<START_TIME>` and `<END_TIME>` with ISO 8601 timestamps in UTC, for example `2026-01-01T00:00:00Z`. Test results are kept for 7 days.

  3. Get response time percentiles (p50, p90, p95, p99) for the same time range:
         
         cf zero-trust dex test-results http percentiles get <TEST_ID> \
           --from <START_TIME> \
           --to <END_TIME>

For a traceroute test, use `cf zero-trust dex test-results traceroute percentiles get` with the same options.




## View results for an individual device

To view analytics on a per-device level:

  1. In [Cloudflare One ↗︎](https://one.dash.cloudflare.com/), go to **Team & Resources** > **Devices** > **Your devices**.
  2. Select the device you want to view, and then select **View details**.
  3. Select the **Tests** tab.
  4. Select a test to view detailed results.



  1. Find the device ID:
         
         cf zero-trust devices list --search "<DEVICE_NAME>"

  2. Add `--device-id <DEVICE_ID>` to the commands in View results for all devices. For example:
         
         cf zero-trust dex overview tests list --device-id <DEVICE_ID>




## Export DEX application test logs

You can use [Logpush](https://developers.cloudflare.com/cloudflare-one/insights/logs/logpush/) to export [DEX application test](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/dex_application_tests/) data to [R2](https://developers.cloudflare.com/r2/) (Cloudflare's object storage), a third-party cloud storage bucket, or a Security Information and Event Management (SIEM) tool. This is useful if you need to retain test data beyond the [7-day log retention period](https://developers.cloudflare.com/cloudflare-one/insights/logs/#log-retention) or correlate DEX data with other log sources.

## Related resources

  * [DEX HTTP test](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/http/) \- Send a `GET` request from enrolled devices to a web application and measure response times.
  * [DEX Traceroute test](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/traceroute/) \- Map the network route between a device and a server, showing each hop along the path.
  * [DEX rules](https://developers.cloudflare.com/cloudflare-one/insights/dex/rules/) \- Define which users or groups a test applies to, using selectors such as user email, user group, operating system, or managed network.



[PreviousTraceroute test](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/traceroute/)[NextRules](https://developers.cloudflare.com/cloudflare-one/insights/dex/rules/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/insights/dex/tests/view-results.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
