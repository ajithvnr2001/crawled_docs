---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanLatentVideo/
title: \u041f\u0443\u0441\u0442\u043e\u0439 \u043b\u0430\u0442\u0435\u043d\u0442 Hunyuan Video 1.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.324545+00:00
---

# Пустой латент Hunyuan Video 1.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanLatentVideo/

Hunyuan Video

# Пустой латент Hunyuan Video 1.0 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EmptyHunyuanLatentVideo аналогичен узлу EmptyLatentImage.

Копировать страницуКопировать страницу

Узел `EmptyHunyuanLatentVideo` аналогичен узлу `EmptyLatentImage`. Его можно рассматривать как чистый холст для генерации видео, где ширина, высота и длина определяют свойства холста, а размер пакета задаёт количество создаваемых холстов. Этот узел создаёт пустые холсты, готовые к последующим задачам генерации видео.

## Входные данные

Параметр| Описание| Тип Comfy  
---|---|---  
`ширина`| Ширина видео, по умолчанию 848, минимум 16, максимум `nodes.MAX_RESOLUTION`, шаг 16.| `INT`  
`высота`| Высота видео, по умолчанию 480, минимум 16, максимум `nodes.MAX_RESOLUTION`, шаг 16.| `INT`  
`длина`| Длина видео, по умолчанию 25, минимум 1, максимум `nodes.MAX_RESOLUTION`, шаг 4.| `INT`  
`размер_пакета`| Размер пакета, по умолчанию 1, минимум 1, максимум 4096.| `INT`  
  
## Выходные данные

Параметр| Описание| Тип Comfy  
---|---|---  
`samples`| Сгенерированные латентные образцы видео, содержащие нулевые тензоры, готовые к обработке и задачам генерации.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHunyuanLatentVideo/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyHunyuanLatentVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyHunyuanLatentVideo)

[Пустой латент изображения Hunyuan](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanImageLatent)[Пустой латент Hunyuan Video 1.5](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanVideo15Latent)
