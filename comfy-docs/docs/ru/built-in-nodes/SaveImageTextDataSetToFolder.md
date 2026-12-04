---
url: https://docs.comfy.org/ru/built-in-nodes/SaveImageTextDataSetToFolder/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u043d\u0430\u0431\u043e\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 \u0438 \u0442\u0435\u043a\u0441\u0442\u043e\u0432 \u0432 \u043f\u0430\u043f\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:03.623645+00:00
---

# Сохранить набор изображений и текстов в папку - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveImageTextDataSetToFolder/

изображение

# Сохранить набор изображений и текстов в папку - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Save Image-Text (to Folder) сохраняет набор пар «изображение — текстовая подпись» в папку внутри выходной директории ComfyUI.

Копировать страницуКопировать страницу

Save Image-Text (to Folder) сохраняет набор пар «изображение — текстовая подпись» в папку внутри выходной директории ComfyUI. Каждое изображение записывается как PNG-файл, а соответствующая ему подпись — как TXT-файл с тем же базовым именем, поэтому каждое изображение оказывается в паре со своим описанием.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`images`| Список изображений для сохранения.| IMAGE| Да| -  
`texts`| Список текстовых подписей для сохранения. Этот вход необязателен.| STRING| Нет| -  
`folder_name`| Имя папки для сохранения изображений (внутри выходной директории). (по умолчанию: “dataset”)| STRING| Да| -  
`filename_prefix`| Префикс для имён сохраняемых файлов изображений. (по умолчанию: “image”)| STRING| Да| -  
`режим`| Перезаписывать существующие файлы или увеличивать имена файлов, чтобы избежать перезаписи. (по умолчанию: “overwrite”)| COMBO| Да| ”overwrite"  
"increment”  
  
**Примечание:** Вход `images` является списком, и узел получает как `images`, так и `texts` в виде списков. Вход `texts` необязателен; если он указан, это должен быть список текстовых подписей, содержащий столько же элементов, сколько `images`. Каждая подпись сохраняется как файл `.txt`, соответствующий парному изображению. В режиме `overwrite` файлы именуются `{filename_prefix}_{index}.png` и заменяют любые существующие файлы с тем же именем. В режиме `increment` к именам файлов добавляется уникальный счётчик, чтобы существующие файлы не перезаписывались. `folder_name` должен разрешаться в путь внутри выходной директории; имена папок, которые пытаются выйти за её пределы (например, с помощью `..`), отклоняются.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
-| Этот узел не возвращает данных. Он сохраняет файлы напрямую в файловую систему.| -  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveImageTextDataSetToFolder/ru.md)

* * *

**Source fingerprint (SHA-256):** `46c5a04ba1befedf62b75abbff2442dde934048f365fa7e2604ea37e70d8fdcb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveImageTextDataSetToFolder.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveImageTextDataSetToFolder)

[Сохранить набор изображений в папку](https://docs.comfy.org/ru/built-in-nodes/SaveImageDataSetToFolder)[SaveSVGNode](https://docs.comfy.org/ru/built-in-nodes/SaveSVGNode)
