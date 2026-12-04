---
url: https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageGIFNode/
title: OpenAI GPT Image 2.6 GIF - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.932264+00:00
---

# OpenAI GPT Image 2.6 GIF - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageGIFNode/

Openai

# OpenAI GPT Image 2.6 GIF - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

OpenAI GPT Image 2.6 GIF создаёт анимированный GIF по промпту с помощью моделей GPT Image от OpenAI и возвращает его в виде пакета кадров вместе с частотой

Копировать страницуКопировать страницу

## Обзор

OpenAI GPT Image 2.6 GIF создаёт анимированный GIF по промпту с помощью моделей GPT Image от OpenAI и возвращает его в виде пакета кадров вместе с частотой кадров, поэтому результат можно сразу передать в узел сохранения видео или анимированных изображений. Доступны две модели: `gpt-image-2.6-flare` и `gpt-image-2.6-sunburst`.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель GPT Image, используемая для анимации.| DYNAMIC_COMBO| Да| `"gpt-image-2.6-flare"`  
`"gpt-image-2.6-sunburst"`  
  
### Входы gpt-image-2.6-flare и gpt-image-2.6-sunburst

Обе модели используют одинаковые параметры.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Что анимировать. (по умолчанию: `""`)| STRING| Да| N/A  
`размер`| Размер каждого кадра. Большие размеры подходят только для меньшего количества кадров. (по умолчанию: `"512x512"`)| COMBO| Да| `"384x384"`  
`"512x512"`  
`"640x640"`  
`"720x720"`  
`"768x768"`  
`"960x960"`  
`"512x288"`  
`"288x512"`  
`"1024x576"`  
`"576x1024"`  
`"1280x720"`  
`"720x1280"`  
`число кадров`| Количество кадров. Кадры тарифицируются по диапазонам: от 2 до 8, 9, от 10 до 12, от 13 до 16. (по умолчанию: `9`)| INT| Да| от 2 до 16  
`длительность кадра (мс)`| Как долго отображается каждый кадр, в миллисекундах. (по умолчанию: `200`)| INT| Да| от 20 до 2000 (шаг 10)  
`фон`| Фон кадра. Прозрачность сохраняется узлами Save WEBM with vp9, Save Animated WEBP и Save Animated PNG. (по умолчанию: `"opaque"`)| COMBO| Да| `"opaque"`  
`"transparent"`  
`качество`| Качество изображения. Более высокие уровни стоят дороже и требуют больше времени. (по умолчанию: `"low"`)| COMBO| Да| `"low"`  
`"medium"`  
`"high"`  
`"xhigh"`  
`"max"`  
`сложность`| Насколько детально модель планирует анимацию перед рендерингом. (по умолчанию: `"high"`)| COMBO| Да| `"low"`  
`"medium"`  
`"high"`  
`сид`| Управляет тем, будет ли узел запускаться повторно; результаты недетерминированы независимо от seed. (по умолчанию: `42`)| INT| Да| от 0 до 2147483647  
  
**Ограничения параметров:**

  * Частота кадров рассчитывается на основе `model.frame_duration_ms`: 200 мс соответствуют 5 fps.
  * Большой `model.size` в сочетании с большим `model.frame_count` недоступен; на ценовом бейдже отображается сообщение «Размер слишком велик для этого количества кадров».



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`frames`| Анимация в виде пакета кадров, готовая для узла сохранения видео или анимированных изображений.| IMAGE  
`fps`| Кадров в секунду; считывается из длительности кадра возвращённого GIF.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpenAIGPTImageGIFNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `e47ebaef90f8b2618ef3c2659778f75ac9763013dcc515ba5650764ce49da951`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/OpenAIGPTImageGIFNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/OpenAIGPTImageGIFNode)

[OpenAI GPT Image 2.6](https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageNodeV3)[OpenAI GPT Image 2.6 SVG](https://docs.comfy.org/ru/built-in-nodes/OpenAIGPTImageSVGNode)
