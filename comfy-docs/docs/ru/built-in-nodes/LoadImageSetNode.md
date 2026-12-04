---
url: https://docs.comfy.org/ru/built-in-nodes/LoadImageSetNode/
title: LoadImageSetNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.506004+00:00
---

# LoadImageSetNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadImageSetNode/

изображение

# LoadImageSetNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoadImageSetNode загружает несколько изображений из входной директории для пакетной обработки и целей обучения.

Копировать страницуКопировать страницу

Узел LoadImageSetNode загружает несколько изображений из входной директории для пакетной обработки и целей обучения. Он поддерживает различные форматы изображений и может опционально изменять их размер с помощью разных методов. Этот узел обрабатывает все выбранные изображения как пакет и возвращает их в виде единого тензора.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`images`| Выберите несколько изображений из входной директории. Поддерживаются форматы PNG, JPG, JPEG, WEBP, BMP, GIF, JPE, APNG, TIF и TIFF. Позволяет пакетный выбор изображений.| IMAGE| Да| Несколько файлов изображений  
`resize_method`| Необязательный метод изменения размера загруженных изображений (по умолчанию: “None”). Выберите “None” для сохранения исходных размеров, “Stretch” для принудительного изменения размера, “Crop” для сохранения соотношения сторон путем обрезки или “Pad” для сохранения соотношения сторон путем добавления полей.| STRING| Нет| ”None"  
"Stretch"  
"Crop"  
"Pad”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Тензор, содержащий все загруженные изображения в виде пакета для дальнейшей обработки.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageSetNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `acf0255bcf170ef3ac3b86a3f3e060c3b81064ca8924918a026ec8e3b86f7ac0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadImageSetNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadImageSetNode)

[LoadImageSetFromFolderNode](https://docs.comfy.org/ru/built-in-nodes/LoadImageSetFromFolderNode)[Загрузить набор изображений и текстов из папки](https://docs.comfy.org/ru/built-in-nodes/LoadImageTextDataSetFromFolder)
