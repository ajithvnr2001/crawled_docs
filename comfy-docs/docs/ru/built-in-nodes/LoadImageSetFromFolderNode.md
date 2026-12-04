---
url: https://docs.comfy.org/ru/built-in-nodes/LoadImageSetFromFolderNode/
title: LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.557983+00:00
---

# LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadImageSetFromFolderNode/

изображение

# LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoadImageSetFromFolderNode загружает несколько изображений из указанной папки для целей обучения.

Копировать страницуКопировать страницу

Узел LoadImageSetFromFolderNode загружает несколько изображений из указанной папки для целей обучения. Он автоматически определяет распространённые форматы изображений и может опционально изменять их размер с помощью различных методов перед возвратом в виде пакета.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`folder`| Папка для загрузки изображений.| STRING| Да| Доступно несколько вариантов  
`resize_method`| Метод изменения размера изображений (по умолчанию: “None”).| STRING| Нет| ”None"  
"Stretch"  
"Crop"  
"Pad”  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Пакет загруженных изображений в виде единого тензора.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageSetFromFolderNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `46fcfbf6a2ad95e707e32e54ed7b4c06bfd1cc290df122042187689f41bed828`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadImageSetFromFolderNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadImageSetFromFolderNode)

[Загрузить изображение (из выходных данных)](https://docs.comfy.org/ru/built-in-nodes/LoadImageOutput)[LoadImageSetNode](https://docs.comfy.org/ru/built-in-nodes/LoadImageSetNode)
