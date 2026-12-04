---
url: https://docs.comfy.org/ru/built-in-nodes/VoxelToMeshBasic/
title: VoxelToMeshBasic - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.932564+00:00
---

# VoxelToMeshBasic - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VoxelToMeshBasic/

3d

# VoxelToMeshBasic - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VoxelToMeshBasic преобразует трёхмерные воксельные данные в полигональную сетку.

Копировать страницуКопировать страницу

Узел VoxelToMeshBasic преобразует трёхмерные воксельные данные в полигональную сетку. Он обрабатывает воксельные объёмы, применяя пороговое значение для определения того, какие части объёма станут сплошными поверхностями в результирующей сетке. Узел выводит полную структуру сетки с вершинами и гранями, которая может использоваться для 3D-рендеринга и моделирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`воксель`| Трёхмерные воксельные данные для преобразования в сетку| VOXEL| Да| -  
`порог`| Пороговое значение, используемое для определения того, какие воксели станут частью поверхности сетки (по умолчанию: 0.6)| FLOAT| Да| -1.0 до 1.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MESH`| Сгенерированная трёхмерная сетка, содержащая вершины и грани| MESH  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VoxelToMeshBasic/ru.md)

* * *

**Source fingerprint (SHA-256):** `36df962c84c99a83f243a59b6387874e42e7d05323bd84079dbab112d2f1b67c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VoxelToMeshBasic.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VoxelToMeshBasic)

[VoxelToMesh](https://docs.comfy.org/ru/built-in-nodes/VoxelToMesh)[EasyCache](https://docs.comfy.org/ru/built-in-nodes/EasyCache)
