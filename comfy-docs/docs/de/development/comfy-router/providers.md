---
url: https://docs.comfy.org/de/development/comfy-router/providers/
title: Serving-Anbieter im Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:27.523686+00:00
---

# Serving-Anbieter im Comfy Router - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/providers/

## Auf dieser Seite

Nach oben

  * Anbieterabdeckung



Modelle

# Serving-Anbieter im Comfy Router

Seite kopierenSeite kopieren

Erfahren Sie, welche Anbieter die einzelnen Comfy Router Modelle bedienen und wie Sie einen alternativen Anbieter auswählen.

Seite kopierenSeite kopieren

Jedes Modell verwendet `POST /v2/models/{provider}/{model}`. Comfy ist der Standardanbieter. Bei Modellen mit alternativer Abdeckung wählt `model_provider` einen anderen Anbieter, ohne die Modell-ID oder den Request-Body zu ändern. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz.

## Anbieterabdeckung

Modell / Anbieter| **Comfy (Standard)**| **fal**| **Higgsfield**| **MiniMax**| **Pika**| **Runware**| **Tencent**| **WaveSpeed**  
---|---|---|---|---|---|---|---|---  
[Dreamina Seedance 2.0 260128](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)| ✓| ✓| ✓*| -| ✓*| ✓| -| ✓*  
[Dreamina Seedance 2.5 260628](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code)| ✓| ✓| ✓*| -| -| ✓*| -| ✓*  
[Gemini 2.5 Flash Image](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-2-5-flash-image/code)| ✓| -| -| ✓| -| -| -| -  
[Gemini Nano Banana 2.1](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code)| ✓| -| -| ✓| -| -| -| -  
[GPT Image 2](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.5 Flare](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-5-flare/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.5 Sunburst](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-5-sunburst/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.6 Flare](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-6-flare/code)| ✓| -| -| ✓| -| -| -| -  
[GPT Image 2.6 Sunburst](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code)| ✓| -| -| ✓| -| -| -| -  
[Kling 3.0 Turbo](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-3-0-turbo/code)| ✓| -| ✓| -| -| -| -| -  
[Kling V3](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3/code)| ✓| -| ✓*| -| -| -| ✓*| -  
[Nano Banana 2](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-2/code)| ✓| ✓| -| ✓| ✓| ✓| -| ✓  
[Nano Banana Pro](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-pro/code)| ✓| ✓| -| ✓| ✓| ✓| -| ✓  
[Wan 3.0 Video](https://docs.comfy.org/de/development/comfy-router/models/wan/wan3-0-video/code)| ✓| -| ✓| -| -| -| -| -  
  
* Dieser Anbieter stellt das Modell mit engeren Limits als der Standardanbieter bereit; siehe die Modellseite. `strict_mode=false` (Standard) übersetzt die native Anfrage und Antwort für den ausgewählten Anbieter. Felder, die nicht übersetzt werden können, werden im Response-Header `X-Comfy-Router-Dropped-Params` aufgeführt.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/providers.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/providers)

[Preise](https://docs.comfy.org/de/development/comfy-router/pricing)[Claude Fable 5.1](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-fable-5-1/code)
