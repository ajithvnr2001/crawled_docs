---
url: https://docs.comfy.org/ru/built-in-nodes/Morphology/
title: \u041c\u043e\u0440\u0444\u043e\u043b\u043e\u0433\u0438\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.355906+00:00
---

# Морфология изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Morphology/

Filters

# Морфология изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Morphology применяет к изображениям различные морфологические операции — математические методы, используемые для обработки и анализа форм на изображениях.

Копировать страницуКопировать страницу

Узел Morphology применяет к изображениям различные морфологические операции — математические методы, используемые для обработки и анализа форм на изображениях. Он может выполнять такие операции, как эрозия, дилатация, открытие, закрытие и другие, с использованием настраиваемого размера ядра для управления силой эффекта.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для обработки| IMAGE| Да| -  
`операция`| Применяемая морфологическая операция (по умолчанию: “erode”)| STRING| Да| `"erode"`  
`"dilate"`  
`"open"`  
`"close"`  
`"gradient"`  
`"bottom_hat"`  
`"top_hat"`  
`размер_ядра`| Размер структурирующего элемента (ядра) (по умолчанию: 3). Должен быть нечётным числом.| INT| Да| 3-999  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Обработанное изображение после применения морфологической операции| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/ru.md)

* * *

**Source fingerprint (SHA-256):** `7f6224a0e58fbb7263267b377394e119c6f8d65d16af4ce492ca9504654af7b4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Morphology.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Morphology)

[Резкость изображения](https://docs.comfy.org/ru/built-in-nodes/ImageSharpen)[Преобразовать DA3 Geometry в Mesh](https://docs.comfy.org/ru/built-in-nodes/DA3GeometryToMesh)
