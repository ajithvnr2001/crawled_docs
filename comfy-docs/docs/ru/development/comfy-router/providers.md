---
url: https://docs.comfy.org/ru/development/comfy-router/providers/
title: \u041f\u0440\u043e\u0432\u0430\u0439\u0434\u0435\u0440\u044b \u043e\u0431\u0441\u043b\u0443\u0436\u0438\u0432\u0430\u043d\u0438\u044f Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:06.695363+00:00
---

# Провайдеры обслуживания Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/providers/

## На этой странице

Наверх

  * Покрытие провайдеров



Модели

# Провайдеры обслуживания Comfy Router

Копировать страницуКопировать страницу

Узнайте, какие провайдеры могут обслуживать каждую модель Comfy Router и как выбрать другого провайдера.

Копировать страницуКопировать страницу

Каждая модель использует `POST /v2/models/{provider}/{model}`. Comfy является провайдером по умолчанию. Для моделей с альтернативным покрытием `model_provider` выбирает другого провайдера без изменения ID модели или тела запроса. См. [`model_provider`, `strict_mode` и `fallback_provider`](https://docs.comfy.org/ru/development/comfy-router/reference#post-v2modelsprovidermodel) в справочнике по API.

## Покрытие провайдеров

Модель / провайдер| **Comfy (по умолчанию)**| **fal**| **Higgsfield**| **MiniMax**| **Pika**| **Runware**| **Tencent**| **WaveSpeed**  
---|---|---|---|---|---|---|---|---  
[Dreamina Seedance 2.0 260128](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)| ✓| ✓| ✓*| -| ✓*| ✓| -| ✓*  
[Dreamina Seedance 2.5 260628](https://docs.comfy.org/ru/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code)| ✓| ✓| ✓*| -| -| ✓*| -| ✓*  
[Gemini 2.5 Flash Image](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-2-5-flash-image/code)| ✓| -| -| ✓| -| -| -| -  
[Gemini Nano Banana 2.1](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-nano-banana-2-1/code)| ✓| -| -| ✓| -| -| -| -  
[GPT Image 2](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.5 Flare](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-5-flare/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.5 Sunburst](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-5-sunburst/code)| ✓| ✓| -| ✓| -| ✓| -| ✓  
[GPT Image 2.6 Flare](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-6-flare/code)| ✓| -| -| ✓| -| -| -| -  
[GPT Image 2.6 Sunburst](https://docs.comfy.org/ru/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code)| ✓| -| -| ✓| -| -| -| -  
[Kling 3.0 Turbo](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-3-0-turbo/code)| ✓| -| ✓| -| -| -| -| -  
[Kling V3](https://docs.comfy.org/ru/development/comfy-router/models/kling/kling-v3/code)| ✓| -| ✓*| -| -| -| ✓*| -  
[Nano Banana 2](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-2/code)| ✓| ✓| -| ✓| ✓| ✓| -| ✓  
[Nano Banana Pro](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-pro/code)| ✓| ✓| -| ✓| ✓| ✓| -| ✓  
[Wan 3.0 Video](https://docs.comfy.org/ru/development/comfy-router/models/wan/wan3-0-video/code)| ✓| -| ✓| -| -| -| -| -  
  
* Этот провайдер обслуживает модель с более узкими ограничениями, чем провайдер по умолчанию; см. страницу модели. `strict_mode=false` (значение по умолчанию) транслирует нативный запрос и ответ для выбранного провайдера. Поля, которые невозможно транслировать, перечисляются в заголовке ответа `X-Comfy-Router-Dropped-Params`.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/providers.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/providers)

[Цены](https://docs.comfy.org/ru/development/comfy-router/pricing)[Claude Fable 5.1](https://docs.comfy.org/ru/development/comfy-router/models/anthropic/claude-fable-5-1/code)
