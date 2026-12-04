---
url: https://docs.comfy.org/ru/built-in-nodes/LoadImageTextSetFromFolderNode/
title: LoadImageTextSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.655896+00:00
---

# LoadImageTextSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadImageTextSetFromFolderNode/

изображение

# LoadImageTextSetFromFolderNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает пакет изображений и соответствующие им текстовые подписи из указанной директории для целей обучения.

Копировать страницуКопировать страницу

Загружает пакет изображений и соответствующие им текстовые подписи из указанной директории для целей обучения. Узел автоматически ищет файлы изображений и связанные с ними файлы текстовых подписей, обрабатывает изображения в соответствии с заданными настройками изменения размера и кодирует подписи с помощью предоставленной модели CLIP.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`folder`| Папка для загрузки изображений.| STRING| Да| -  
`clip`| Модель CLIP, используемая для кодирования текста.| CLIP| Да| -  
`resize_method`| Метод изменения размера изображений (по умолчанию: “None”).| COMBO| Нет| ”None"  
"Stretch"  
"Crop"  
"Pad”  
`width`| Ширина для изменения размера изображений. -1 означает использование исходной ширины (по умолчанию: -1).| INT| Нет| от -1 до 10000  
`height`| Высота для изменения размера изображений. -1 означает использование исходной высоты (по умолчанию: -1).| INT| Нет| от -1 до 10000  
  
**Примечание:** Входной параметр CLIP должен быть действительным и не может быть None. Если модель CLIP получена из узла загрузки контрольной точки, убедитесь, что контрольная точка содержит действительную модель CLIP или модель текстового кодировщика. **Примечание о структуре папок:** Узел поддерживает структуру папок kohya-ss/sd-scripts. Если имя подпапки начинается с числа, за которым следует символ подчеркивания (например, `5_myclass`), это число используется как количество повторений, и изображения внутри этой подпапки будут загружены соответствующее количество раз.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Пакет загруженных и обработанных изображений.| IMAGE  
`CONDITIONING`| Закодированные данные conditioning из текстовых подписей.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageTextSetFromFolderNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `ffd6399783fc281a58bae811112d9ecacb51ab8ea3b512befa9b9fab2c6860de`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadImageTextSetFromFolderNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadImageTextSetFromFolderNode)

[Загрузить набор изображений и текстов из папки](https://docs.comfy.org/ru/built-in-nodes/LoadImageTextDataSetFromFolder)[Загрузить LoRA](https://docs.comfy.org/ru/built-in-nodes/LoraLoader)
