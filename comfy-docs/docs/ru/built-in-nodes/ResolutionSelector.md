---
url: https://docs.comfy.org/ru/built-in-nodes/ResolutionSelector/
title: \u0412\u044b\u0431\u043e\u0440 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:56.146462+00:00
---

# Выбор разрешения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ResolutionSelector/

Utilities

# Выбор разрешения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Resolution Selector вычисляет ширину и высоту в пикселях на основе выбранного соотношения сторон и целевого общего разрешения в мегапикселях.

Копировать страницуКопировать страницу

Узел Resolution Selector вычисляет ширину и высоту в пикселях на основе выбранного соотношения сторон и целевого общего разрешения в мегапикселях. Он полезен для создания согласованных размеров для других узлов, таких как узел Empty Latent Image.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`aspect_ratio`| Соотношение сторон для выходных размеров (по умолчанию: `"1:1 (Square)"`).| COMBO| Да| `"1:1 (Square)"`  
`"2:3 (Portrait Photo)"`  
`"3:2 (Photo)"`  
`"3:4 (Portrait Standard)"`  
`"4:3 (Standard)"`  
`"9:16 (Portrait Widescreen)"`  
`"16:9 (Widescreen)"`  
`"21:9 (Ultrawide)"`  
`megapixels`| Целевое общее количество мегапикселей. 1.0 MP ≈ 1024x1024 для квадратного формата (по умолчанию: 1.0).| FLOAT| Да| 0.1 - 16.0 (шаг: 0.01)  
`preview`| Живой предпросмотр рассчитанного выходного разрешения. Этот виджет только для чтения обновляется автоматически и не принимает пользовательский ввод.| RESOLUTION_PREVIEW| Нет| Н/Д  
`кратность`| Ближайшее кратное результата, к которому нужно привести выбранное разрешение (по умолчанию: 8).| INT| Нет| 8 - 128 (шаг: 4)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`width`| Рассчитанная ширина в пикселях с учётом выбранного кратного.| INT  
`height`| Рассчитанная высота в пикселях с учётом выбранного кратного.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResolutionSelector/ru.md)

* * *

**Source fingerprint (SHA-256):** `d97624227fa02cd2e2f9bdecb3443f9877402092dcee8c45b721a83739454e18`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ResolutionSelector.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ResolutionSelector)

[Предпросмотр любого](https://docs.comfy.org/ru/built-in-nodes/PreviewAny)[Seed](https://docs.comfy.org/ru/built-in-nodes/SeedNode)
