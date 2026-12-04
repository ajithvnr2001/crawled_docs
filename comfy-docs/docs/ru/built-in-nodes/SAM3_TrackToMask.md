---
url: https://docs.comfy.org/ru/built-in-nodes/SAM3_TrackToMask/
title: SAM3 \u0422\u0440\u0435\u043a \u0432 \u041c\u0430\u0441\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:59.194972+00:00
---

# SAM3 Трек в Маску - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SAM3_TrackToMask/

Detection

# SAM3 Трек в Маску - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Выбирает конкретные отслеживаемые объекты из сессии трекинга SAM3 по их порядковым номерам и объединяет их в единую выходную маску.

Копировать страницуКопировать страницу

## Обзор

Выбирает конкретные отслеживаемые объекты из сессии трекинга SAM3 по их порядковым номерам и объединяет их в единую выходную маску. Это позволяет выбрать, какие объекты сохранить, а какие игнорировать из результатов отслеживания.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`данные_трека`| Данные отслеживания из узла трекера SAM3, содержащие упакованные маски и исходный размер изображения.| SAM3TRACKDATA| Да| Н/Д  
`индексы_объектов`| Индексы объектов через запятую для включения в выходную маску (например, ‘0,2,3’). Если оставить пустым, будут включены все отслеживаемые объекты.| STRING| Нет| Любой список целых чисел через запятую  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`masks`| Единая бинарная маска для каждого кадра, где выбранные объекты объединены в одну маску. Если объекты не выбраны или данные отслеживания отсутствуют, возвращается нулевая маска.| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SAM3_TrackToMask/ru.md)

* * *

**Source fingerprint (SHA-256):** `2da82effc4cdc6655d0d37e281858bf33f7b62d9056629ec810e3ff9b2e7b5a6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SAM3_TrackToMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SAM3_TrackToMask)

[SAM3 Предпросмотр Трека](https://docs.comfy.org/ru/built-in-nodes/SAM3_TrackPreview)[SAM3 Видеотрек](https://docs.comfy.org/ru/built-in-nodes/SAM3_VideoTrack)
