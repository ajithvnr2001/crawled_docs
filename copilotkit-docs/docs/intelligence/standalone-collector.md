---
url: https://docs.copilotkit.ai/intelligence/standalone-collector/
title: Standalone collector
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:56.446432+00:00
---

# Standalone collector

> Source: https://docs.copilotkit.ai/intelligence/standalone-collector/

Features

# Standalone collector

Capture clicks, form edits, page changes, and network requests as AG-UI events in any web app, without CopilotKit.

Copy MarkdownOpen

## OverviewCopy Anchor Link

`@copilotkit/learning` captures clicks, form edits, page changes, and network requests as AG-UI `CUSTOM` events. It sends batches to a sink you provide. This standalone integration is experimental. You host the endpoint that receives the events.

Capture retains browser-visible text, values, headers, bounded body snapshots, and full URLs by default. See [Captured data](https://docs.copilotkit.ai/intelligence/captured-data) for fields, limits, and explicit exclusions.

When you are done, your app sends batches of events to your own endpoint. You can also add events for the outcomes that matter to you.

## Capture eventsCopy Anchor Link

### Install the packageCopy Anchor Link

Copy Text
    
    
    npm install @copilotkit/learning

### Create a collector and start itCopy Anchor Link

src/capture.ts

Copy Text
    
    
    import { createCollector, httpSink } from "@copilotkit/learning";
    
    export const collector = createCollector({
      sink: httpSink("/api/learning-events"),
    });
    
    collector.start({ trajectoryId: crypto.randomUUID() });

Before `start()`, the collector installs nothing. Call `start()` only after the person allows capture.

### Add events for outcomesCopy Anchor Link

Clicks show what a person did. They do not show whether it worked. Emit an event when the outcome is known:

Copy Text
    
    
    collector.emit("report.exported", { format: "csv", rows: 120 });

Use your own names. Built-in names such as `click` are reserved.

### Stop when the session endsCopy Anchor Link

Copy Text
    
    
    collector.stop();

`stop()` removes every listener and patch, then sends queued events once. It does not wait for delivery or retry a failed send.

Your endpoint now receives batches such as `{ "trajectoryId": "...", "events": [...], "dropped": 0 }`.

## Send events somewhere elseCopy Anchor Link

A sink is a function that receives each batch. Use it to forward events to your own service:

Copy Text
    
    
    import { createCollector } from "@copilotkit/learning";
    import type { LearningBatch } from "@copilotkit/learning";
    
    const collector = createCollector({
      sink: async (batch: LearningBatch) => {
        const response = await fetch("https://events.example.com/ingest", {
          method: "POST",
          headers: { "content-type": "application/json" },
          body: JSON.stringify(batch),
        });
        if (!response.ok) throw new Error(`Capture endpoint returned ${response.status}`);
      },
      ignoreUrls: ["https://events.example.com/"],
    });

Add your sink's URL to `ignoreUrls`, so the collector does not record its own requests. `httpSink` does this for you.

## Add context to clicksCopy Anchor Link

`enrich` adds fields to each click from the element that was clicked:

Copy Text
    
    
    const collector = createCollector({
      sink: httpSink("/api/learning-events"),
      enrich: (element) => ({
        section: element.closest("[data-section]")?.getAttribute("data-section") ?? null,
      }),
    });

Capture already includes element text, attributes, and live control values. Use `enrich` for additional app context. Use `beforeSend`, capture flags, or `data-copilotkit-ignore` to exclude data.

For every field and control, see [Captured data](https://docs.copilotkit.ai/intelligence/captured-data). With CopilotKit, use the [`learning` prop](https://docs.copilotkit.ai/intelligence/capture-interactions) instead.

How is this guide?

GoodBad

[Previous PageAPI reference](https://docs.copilotkit.ai/intelligence/trajectories-reference)[Next PageProduct Analytics](https://docs.copilotkit.ai/intelligence/analytics)
