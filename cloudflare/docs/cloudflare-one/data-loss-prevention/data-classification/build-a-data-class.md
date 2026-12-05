---
url: https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/data-classification/build-a-data-class/
title: Build a data class \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-05T10:23:31.028923+00:00
---

# Build a data class · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/data-classification/build-a-data-class/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Data loss prevention](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/)

  4. /[Data classification](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/data-classification/)
  5. /Build a data class



# Build a data class

Last updated Dec 4, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhat a data class doesCreate a data classBuild detection rulesAssign labelsUse a data class in a DLP profile

Data classes are reusable classification rules built from detection entries, other data classes, sensitivity levels, and data tags.

Use a data class when you want to combine multiple signals into a single reusable classification rule that can then be added to custom DLP profiles.

## What a data class does

A data class lets you define classification logic separately from a DLP profile.

Instead of rebuilding the same logic in multiple profiles, you can create one reusable data class and apply it wherever you need it.

Data classes can also assign labels to matched content. This lets you connect raw detections to a broader classification model instead of relying only on direct entry matching in a profile.

## Create a data class

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Data loss prevention** > **Data classification** > **Data classes**.
  2. Select **Create data class**.
  3. Enter a name and optional description.
  4. Build the detection rules for the data class.
  5. Assign the labels you want matching content to receive.
  6. Select **Save**.



Use `cf zero-trust dlp data-classes create` to create a data class. The CLI also supports listing, retrieving, updating, and deleting data classes. Refer to the [DLP CLI commands reference](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/cli-commands/#data-classification) for command options.

## Build detection rules

Data classes use a rule builder to combine multiple signals into one classification rule.

You can build rules from:

  * [detection entries](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/detection-entries/)
  * other existing data classes



Use logical operators such as `AND` and `OR` to control how those conditions are evaluated.

Because data classes can reference other data classes, you can build reusable classification layers instead of recreating the same logic in multiple places. Cloudflare excludes the current data class from the selector to prevent recursive references.

## Assign labels

After you define the rule logic, choose the labels you want matching content to receive.

You can assign:

  * a sensitivity schema and sensitivity level
  * a data tag group and one or more data tags



When content matches the data class, Cloudflare applies those labels to the match.

## Use a data class in a DLP profile

After you create a data class, you can add it to a custom DLP profile.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Data loss prevention** > **Profiles**.
  2. Create or edit a custom DLP profile.
  3. In **Data classes** , select **Add data classes**.
  4. Choose the data classes you want to include, then select **Confirm**.
  5. (Optional) Add direct detection entries or labels to the profile.
  6. Select **Save profile**.



Use `cf zero-trust dlp profiles custom create` or `update` to manage custom profiles and include supported data-class criteria. Confirm the relevant field format with `--help`; see [DLP CLI commands](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/cli-commands/#profiles).

Custom DLP profiles can combine direct detection entries, data classes, and labels in the same profile.

[PreviousConfigure labels and templates](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/data-classification/configure-labels-and-templates/)[NextDetection entries](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/detection-entries/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/data-loss-prevention/data-classification/build-a-data-class.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
