---
url: https://docs.comfy.org/ru/built-in-nodes/SavePointCloud/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u043e\u0431\u043b\u0430\u043a\u043e \u0442\u043e\u0447\u0435\u043a - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.007065+00:00
---

# Сохранить облако точек - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SavePointCloud/

3d

# Сохранить облако точек - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Save Point Cloud сохраняет файл трехмерного облака точек в выходной каталог и при необходимости предоставляет данные предварительного просмотра для

Копировать страницуКопировать страницу

Узел Save Point Cloud сохраняет файл трехмерного облака точек в выходной каталог и при необходимости предоставляет данные предварительного просмотра для 3D-просмотрщика. Он управляет именованием и сохранением файла, а также передает информацию о камере и модели для отображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| Файл облака точек (.ply)| FILE3D_POINT_CLOUD_ANY или FILE3D_PLY| Да| -  
`filename_prefix`| Префикс для имени сохраняемого файла (по умолчанию: “3d/ComfyUI”)| STRING| Да| -  
`viewport_state`| Текущее состояние области просмотра, содержащее информацию о камере и модели| LOAD3D| Да| -  
`model_3d_info`| Дополнительная информация о модели для 3D-просмотрщика| LOAD3D_MODEL_INFO| Нет| -  
`camera_info`| Информация о камере для 3D-просмотрщика| LOAD3D_CAMERA| Нет| -  
`width`| Ширина области предварительного просмотра в пикселях (по умолчанию: 1024)| INT| Да| от 1 до 4096  
`height`| Высота области предварительного просмотра в пикселях (по умолчанию: 1024)| INT| Да| от 1 до 4096  
  
Сохраненный файл записывается в выходной каталог с использованием `filename_prefix` и добавляемым пятизначным счетчиком (например, `3d/ComfyUI_00001.ply`). Если необязательный вход `camera_info` не подключен, информация о камере берется из `viewport_state`; аналогично, если `model_3d_info` не подключен, информация о модели берется из `viewport_state` (или пустого списка, если она недоступна).

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`model_3d`| Сохраненный файл облака точек| FILE3D_POINT_CLOUD_ANY  
`model_3d_info`| Информация о модели для 3D-просмотрщика| LOAD3D_MODEL_INFO  
`camera_info`| Информация о камере для 3D-просмотрщика| LOAD3D_CAMERA  
`width`| Ширина области предварительного просмотра| INT  
`height`| Высота области предварительного просмотра| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SavePointCloud/ru.md)

* * *

**Source fingerprint (SHA-256):** `ce8f005c431843a57d87a4aff2eed7a1604ebdf360f83b3aaaadc3ed364d218a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SavePointCloud.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SavePointCloud)

[SaveGLB](https://docs.comfy.org/ru/built-in-nodes/SaveGLB)[VoxelToMesh](https://docs.comfy.org/ru/built-in-nodes/VoxelToMesh)
