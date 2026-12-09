---
url: https://docs.comfy.org/cloud/enterprise/spend/
title: Investigate workspace spend - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:58.631344+00:00
---

# Investigate workspace spend - ComfyUI

> Source: https://docs.comfy.org/cloud/enterprise/spend/

## On this page

Back to top

  * Find the period that changed
  * Identify the product and model
  * Trace spend to a member, deployment, or API key
  * Check what the data covers



Enterprise

# Investigate workspace spend

Copy pageCopy page

Trace a change in credit usage to a member, model, deployment, or API key using the Usage dashboard on the Developer Platform.

Copy pageCopy page

## Find the period that changed

Open **Usage** on the Developer Platform, select your team’s workspace, and choose **All credit usage**. Use a workspace owner account to investigate spend across members. A member with access only to their own spend sees a personal breakdown.

  1. Select a date range that includes the increase. For example, choose **7d** if you noticed a change this week.
  2. Read **Spend over time** to find the day the increase started. Check the update time before investigating today’s figures. A period marked **In progress** can still accrue usage.
  3. Select a custom range around the days you want to investigate. Ranges use UTC. Keep the range and unit the same as you switch between breakdowns.

![The Usage dashboard prototype with Member selected. Spend over time breaks the daily total down by person.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/usage-spend-over-time.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=f7663bbac7c3cb8ebff0d7d8c294e569)

## Identify the product and model

Choose **Product line**. The table shows how the workspace’s spend divides across products. Compare each row with the previous period. The largest increase may belong to a different product than the one with the highest total spend. Expand the product line that grew. For partner-model usage, its model rows show which model contributed the most credits. To keep investigating that model, open **All product lines** , choose the product line, then select the model. Your chart and table now show that selection.

## Trace spend to a member, deployment, or API key

  * **Member** answers “whose usage changed?” Expand a member’s row to see its sources. To keep one member selected while you compare other breakdowns, choose that person from **All members**.
  * **Source** answers “how did the work run?” Use **All sources** to select a specific deployment or API key. Expand a source’s row to see its product lines. **Signed in** identifies usage from a signed-in session.
  * **Clear filters** returns you to the full workspace for the selected dates. The breakdowns describe the same spend from different angles. Adding their totals together would count the same usage more than once.

![Spend by member in the dashboard prototype, with credits, change versus the previous period, and share of workspace spend.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/usage-spend-by-member.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=c2ac41dd78acf35d78bfefeac60fc6e6) In the example above, Ava used the most credits (1,749), but her spend was flat. Carla used 1,507 credits, up 95%. To investigate the increase, start with Carla and compare her sources for the same dates. For example, if partner-model spend rose during a delivery week, select the model that increased, then switch to **Source**. If one API key accounts for most of the increase, record the key’s displayed name, the model, the dates, and the credits. That gives the integration owner a specific run window to check.

## Check what the data covers

The page shows when detailed recording began for your workspace. Earlier charges can appear together in a **Before** row. Choose a range starting on or after the displayed date to drill into members, sources, and models. If the page says member or source attribution is unavailable, use the product breakdown for that range. To share your findings, choose **Export CSV**. Check the date range, split, and filters in the export dialog before downloading. To track future spend against a monthly amount, [set a workspace budget](https://docs.comfy.org/cloud/enterprise/budgets).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/cloud/enterprise/spend.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cloud/enterprise/spend)

[Budgets and alerts](https://docs.comfy.org/cloud/enterprise/budgets)[Text to Image](https://docs.comfy.org/tutorials/basic/text-to-image)
