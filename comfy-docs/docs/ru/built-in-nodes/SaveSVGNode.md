---
url: https://docs.comfy.org/ru/built-in-nodes/SaveSVGNode/
title: SaveSVGNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.104784+00:00
---

# SaveSVGNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveSVGNode/

изображение

# SaveSVGNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Сохраняет SVG-файлы на диск. Этот узел принимает данные SVG на вход и записывает их в выходной каталог ComfyUI

Копировать страницуКопировать страницу

Сохраняет SVG-файлы на диск. Этот узел принимает данные SVG на вход и записывает их в выходной каталог ComfyUI, автоматически обрабатывая именование файлов с суффиксами-счётчиками. Когда доступна информация о запросе (prompt) workflow, она встраивается непосредственно в SVG-файл как элемент метаданных.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`svg`| Данные SVG для сохранения на диск| SVG| Да| -  
`префикс_имени_файла`| Префикс для сохраняемого файла. Может включать информацию о форматировании, например `%date:yyyy-MM-dd%` или `%Empty Latent Image.width%`, чтобы включать значения из узлов. (по умолчанию: “svg/ComfyUI”)| STRING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`svg`| Исходные данные SVG, передаваемые дальше после сохранения| SVG  
`ui`| Информация о сохранённом файле, включая имя файла, подпапку и тип, для отображения в интерфейсе ComfyUI| DICT  
  
**Примечание:** Этот узел автоматически встраивает метаданные workflow (prompt и дополнительную информацию PNG) в SVG-файл, когда они доступны. Метаданные вставляются как секция CDATA внутри элемента metadata SVG. Файлы сохраняются по шаблону `filename_prefix_00001_.svg`; при обработке пакета `%batch_num%` в префиксе заменяется на индекс текущего элемента пакета. Этот узел является выходным, поэтому он создаёт сохранённый результат в выходной папке, даже если сам файл не отображается как предпросмотр изображения.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveSVGNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `365137d5dacab3142c25945fd97bce4b827d9d7d4dd839986c68f491a28fb805`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveSVGNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveSVGNode)

[Сохранить набор изображений и текстов в папку](https://docs.comfy.org/ru/built-in-nodes/SaveImageTextDataSetToFolder)[Захват с веб-камеры](https://docs.comfy.org/ru/built-in-nodes/WebcamCapture)
