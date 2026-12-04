---
url: https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageSVGNode/
title: OpenAI GPT Image 2.6 SVG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.052218+00:00
---

# OpenAI GPT Image 2.6 SVG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageSVGNode/

Openai

# OpenAI GPT Image 2.6 SVG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

OpenAI GPT Image 2.6 SVG создаёт редактируемый SVG по запросу с помощью моделей OpenAI GPT Image.

Копировать страницуКопировать страницу

## Обзор

OpenAI GPT Image 2.6 SVG создаёт редактируемый SVG по запросу с помощью моделей OpenAI GPT Image. Результат представляет собой векторную разметку, поэтому фигуры и текст остаются редактируемыми в векторном редакторе. Доступны две модели: `gpt-image-2.6-flare` и `gpt-image-2.6-sunburst`.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель GPT Image, используемая для SVG.| DYNAMIC_COMBO| Да| `"gpt-image-2.6-flare"`  
`"gpt-image-2.6-sunburst"`  
  
### Входы gpt-image-2.6-flare и gpt-image-2.6-sunburst

Обе модели используют одинаковые параметры.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Описание SVG для отрисовки. (по умолчанию: `""`)| STRING| Да| Н/Д  
`размер`| Размер референсного изображения, на основе которого создаётся SVG. (по умолчанию: `"1024x1024"`)| COMBO| Да| `"1024x1024"`  
`"1024x1536"`  
`"1536x1024"`  
`фон`| Фон референсного изображения. (по умолчанию: `"auto"`)| COMBO| Да| `"auto"`  
`"opaque"`  
`"transparent"`  
`качество`| Качество референсного изображения, на основе которого создаётся SVG. (по умолчанию: `"low"`)| COMBO| Да| `"low"`  
`"medium"`  
`"high"`  
`"xhigh"`  
`"max"`  
`сложность`| Насколько детально модель планирует референсное изображение перед рендерингом. (по умолчанию: `"high"`)| COMBO| Да| `"low"`  
`"medium"`  
`"high"`  
`сид`| Управляет тем, будет ли узел запускаться повторно; результаты недетерминированы независимо от seed. (по умолчанию: `42`)| INT| Да| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`svg`| Сгенерированное векторное изображение в виде SVG-разметки.| SVG  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpenAIGPTImageSVGNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `8ac2f473b265d3b6857e6280a1c017301b124fc6d671ec83a59c677218062c90`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/OpenAIGPTImageSVGNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/OpenAIGPTImageSVGNode)

[OpenAI GPT Image 2.6 GIF](https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageGIFNode)[Изображение OpenRouter](https://docs.comfy.org/ru/built-in-nodes/OpenRouterImageNode)
