---
url: https://docs.comfy.org/ru/built-in-nodes/LoadImageOutput/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 (\u0438\u0437 \u0432\u044b\u0445\u043e\u0434\u043d\u044b\u0445 \u0434\u0430\u043d\u043d\u044b\u0445) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.607500+00:00
---

# Загрузить изображение (из выходных данных) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadImageOutput/

изображение

# Загрузить изображение (из выходных данных) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoadImageOutput загружает изображения из папки output.

Копировать страницуКопировать страницу

Узел LoadImageOutput загружает изображения из папки output. При нажатии кнопки обновления он обновляет список доступных изображений и автоматически выбирает первое, что упрощает последовательный просмотр сгенерированных изображений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Загружает изображение из папки output. Включает опцию загрузки и кнопку обновления для обновления списка изображений. При нажатии кнопки обновления узел обновляет список изображений и автоматически выбирает первое, что позволяет легко выполнять последовательный просмотр.| COMBO| Да| Доступно несколько вариантов  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Загруженное изображение из папки output| IMAGE  
`mask`| Маска, связанная с загруженным изображением| MASK  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageOutput/ru.md)

* * *

**Source fingerprint (SHA-256):** `d1de0140765c9d5dd393715faa84dc5c3f0e49117391b8823a51b176bcb568d8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadImageOutput.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadImageOutput)

[Загрузить изображение (как маску)](https://docs.comfy.org/ru/built-in-nodes/LoadImageMask)[LoadImageSetFromFolderNode](https://docs.comfy.org/ru/built-in-nodes/LoadImageSetFromFolderNode)
