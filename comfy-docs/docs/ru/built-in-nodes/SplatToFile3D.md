---
url: https://docs.comfy.org/ru/built-in-nodes/SplatToFile3D/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c 3D-\u0444\u0430\u0439\u043b (\u0438\u0437 Splat) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:07.756035+00:00
---

# Создать 3D-файл (из Splat) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SplatToFile3D/

Splat

# Создать 3D-файл (из Splat) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SplatToFile3D преобразует гауссов сплат в объект File3D, который можно использовать с узлами Save или Preview 3D.

Копировать страницуКопировать страницу

Узел SplatToFile3D преобразует гауссов сплат в объект File3D, который можно использовать с узлами Save или Preview 3D. Он поддерживает только один элемент в пакете и позволяет выбирать различные форматы выходных файлов для экспортируемых 3D-данных.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`splat`| Данные гауссова сплата для сериализации в файл| SPLAT| Да| -  
`формат`| Формат выходного 3D-файла. ply: стандартный 3D Gaussian Splat с полными сферическими гармониками. ksplat: mkkellogg SplatBuffer (уровень 0, без сжатия), только базовый цвет. spz: сжатый gzip Niantic (примерно в 10 раз меньше), только базовый цвет (по умолчанию: “ply”)| COMBO| Да| ”ply"  
"ksplat"  
"spz”  
  
Примечание: этот узел поддерживает только один элемент в пакете. Если входной сплат содержит более одного элемента в пакете, узел выводит предупреждение и использует первый элемент. Если указан неподдерживаемый формат, узел вызывает ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`3D-модель`| Объект File3D, содержащий сериализованные данные гауссова сплата в выбранном формате, готовый к сохранению или предпросмотру| FILE3D  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplatToFile3D/ru.md)

* * *

**Source fingerprint (SHA-256):** `4bb49f417a66f25fce577894a67f39bae6157c4eb88ccf8fad77d74141a50409`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SplatToFile3D.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SplatToFile3D)

[Рендер Splat](https://docs.comfy.org/ru/built-in-nodes/RenderSplat)[Извлечь Mesh из Splat](https://docs.comfy.org/ru/built-in-nodes/SplatToMesh)
