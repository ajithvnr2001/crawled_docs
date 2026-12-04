---
url: https://docs.comfy.org/ru/built-in-nodes/TripoImportModelNode/
title: Tripo: \u0418\u043c\u043f\u043e\u0440\u0442 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:14.204661+00:00
---

# Tripo: Импорт модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoImportModelNode/

Tripo

# Tripo: Импорт модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел импортирует внешнюю 3D-модель в Tripo, чтобы узлы постобработки Tripo, такие как Texture, Rig и Convert, могли её использовать.

Копировать страницуКопировать страницу

Этот узел импортирует внешнюю 3D-модель в Tripo, чтобы узлы постобработки Tripo, такие как Texture, Rig и Convert, могли её использовать. Узел загружает файл в Tripo и возвращает ID задачи, который идентифицирует импортированную модель для использования этими узлами. Рекомендуется GLB, поскольку текстуры сохраняются только при встраивании в файл, а для текстурирования импортированной модели требуется промпт текстуры. Этот узел бесплатен для использования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| 3D-модель для импорта (GLB / FBX / OBJ / STL, до 150 МБ). Файлы OBJ и STL не содержат встроенных текстур.| FILE3D| Да| GLB  
FBX  
OBJ  
STL  
Любой 3D-формат  
  
**Примечание:** Поддерживаются только форматы GLB, FBX, OBJ и STL. GLTF (.gltf) нельзя импортировать, поскольку он ссылается на внешние файлы; вместо этого экспортируйте единый файл GLB. Размер файла модели должен быть не более 150 МБ. Рекомендуется GLB, поскольку текстуры сохраняются при импорте только если они встроены в файл. Файлы OBJ и STL не содержат встроенных текстур. Для текстурирования импортированной модели требуется промпт текстуры.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model task_id`| ID задачи, идентифицирующий импортированную модель, для использования с узлами постобработки Tripo| MODEL_TASK_ID  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoImportModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `bf91e964c5705f7377868dd06bbf5d57b41cc3607fc377cd45886d3d6c5ceddc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoImportModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoImportModelNode)

[Tripo: Из изображения в мультиракурс](https://docs.comfy.org/ru/built-in-nodes/TripoImageToMultiviewNode)[Tripo: Дополнение частей сетки](https://docs.comfy.org/ru/built-in-nodes/TripoMeshCompleteNode)
