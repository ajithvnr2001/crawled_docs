---
url: https://docs.comfy.org/ru/built-in-nodes/Tencent3DPartNode/
title: Hunyuan3D: 3D Part - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.814144+00:00
---

# Hunyuan3D: 3D Part - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Tencent3DPartNode/

Tencent

# Hunyuan3D: 3D Part - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для автоматического определения и создания компонентов 3D-модели на основе её структуры.

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для автоматического определения и создания компонентов 3D-модели на основе её структуры. Он принимает FBX-модель, обрабатывает её и возвращает новый FBX-файл.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| 3D-модель в формате FBX. Модель должна содержать менее 30000 граней.| FILE3D| Да| FBX, Any  
`seed`| Сид управляет тем, должен ли узел перезапускаться; результаты недетерминированы независимо от сида. (по умолчанию: 0)| INT| Да| 0 до 2147483647  
  
**Примечание:** Входной параметр `model_3d` поддерживает только файлы в формате FBX. Если указан другой 3D-формат файла, узел вызовет ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`FBX`| Обработанная 3D-модель, возвращаемая в виде FBX-файла.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `827b42559f4b2c341f08c58f53778d27c1c6afce607c36c8d1eae7c208c6a738`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Tencent3DPartNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Tencent3DPartNode)

[Rodin 3D Generate - Сглаженная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Smooth)[Hunyuan3D: Редактирование 3D-текстуры](https://docs.comfy.org/ru/built-in-nodes/Tencent3DTextureEditNode)
