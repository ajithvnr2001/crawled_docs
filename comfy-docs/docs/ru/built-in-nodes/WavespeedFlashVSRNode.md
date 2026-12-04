---
url: https://docs.comfy.org/ru/built-in-nodes/WavespeedFlashVSRNode/
title: FlashVSR \u0412\u0438\u0434\u0435\u043e \u0410\u043f\u0441\u043a\u0435\u0439\u043b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:23.627850+00:00
---

# FlashVSR Видео Апскейл - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/WavespeedFlashVSRNode/

Wavespeed

# FlashVSR Видео Апскейл - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел WavespeedFlashVSRNode — это быстрый высококачественный апскейлер видео

Копировать страницуКопировать страницу

Узел WavespeedFlashVSRNode — это быстрый высококачественный апскейлер видео, который повышает разрешение и восстанавливает четкость для видео с низким разрешением или размытых записей. Он обрабатывает входное видео и выводит новое видео с выбранным пользователем более высоким разрешением.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Входной видеофайл для повышения разрешения. Должен быть в формате MP4 с длительностью от 5 секунд до 10 минут.| VIDEO| Да| Н/Д  
`целевое_разрешение`| Желаемое разрешение для выходного видео после апскейла.| STRING| Да| `"720p"`  
`"1080p"`  
`"2K"`  
`"4K"`  
  
**Ограничения по входным данным:**

  * Входной файл `video` должен быть в формате MP4.
  * Длительность входного `video` должна составлять от 5 секунд до 10 минут (600 секунд).



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Видеофайл с повышенным разрешением до выбранного целевого разрешения.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WavespeedFlashVSRNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `9a495889753ac866177921727228846d8ef9516c54ccd9aa425350b87237c397`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/WavespeedFlashVSRNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/WavespeedFlashVSRNode)

[Wan Text to Video](https://docs.comfy.org/ru/built-in-nodes/WanTextToVideoApi)[Масштабирование видео Clarity AI Crystal](https://docs.comfy.org/ru/built-in-nodes/ClarityCrystalVideoUpscaleNode)
