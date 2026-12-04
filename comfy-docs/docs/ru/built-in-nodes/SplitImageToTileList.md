---
url: https://docs.comfy.org/ru/built-in-nodes/SplitImageToTileList/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u043d\u0430 \u0441\u043f\u0438\u0441\u043e\u043a \u0442\u0430\u0439\u043b\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:08.895591+00:00
---

# Разделить изображение на список тайлов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SplitImageToTileList/

Batch

# Разделить изображение на список тайлов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Split Image into List of Tiles разделяет одно входное изображение на серию меньших, перекрывающихся прямоугольных областей, называемых тайлами.

Копировать страницуКопировать страницу

Узел Split Image into List of Tiles разделяет одно входное изображение на серию меньших, перекрывающихся прямоугольных областей, называемых тайлами. Он создает пакетный список этих тайлов, которые могут быть обработаны по отдельности другими узлами. Можно задать размер каждого тайла и величину перекрытия между ними.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение, которое будет разделено на тайлы.| IMAGE| Да| -  
`tile_width`| Ширина каждого выходного тайла в пикселях (по умолчанию: 1024).| INT| Да| от 64 до 1048576  
`tile_height`| Высота каждого выходного тайла в пикселях (по умолчанию: 1024).| INT| Да| от 64 до 1048576  
`overlap`| Количество пикселей, на которое будут перекрываться соседние тайлы (по умолчанию: 128).| INT| Да| от 0 до 4096  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`image`| Пакетный список, содержащий все отдельные тайлы изображения.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitImageToTileList/ru.md)

* * *

**Source fingerprint (SHA-256):** `26991a325b7b9358cd7338348e93c57695b1ed1aa1983962794f889c94c34547`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SplitImageToTileList.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SplitImageToTileList)

[Перемешать набор изображений и текстов](https://docs.comfy.org/ru/built-in-nodes/ShuffleImageTextDataset)[Преобразовать цветовое пространство изображения](https://docs.comfy.org/ru/built-in-nodes/ImageColorSpace)
