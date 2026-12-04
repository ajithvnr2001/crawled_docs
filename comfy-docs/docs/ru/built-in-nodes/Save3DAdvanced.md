---
url: https://docs.comfy.org/ru/built-in-nodes/Save3DAdvanced/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c 3D (\u0440\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u043d\u043e) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:02.189553+00:00
---

# Сохранить 3D (расширенно) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Save3DAdvanced/

3d

# Сохранить 3D (расширенно) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Сохраняет 3D-модель в файл в выходном каталоге ComfyUI и создаёт предпросмотр сохранённой сцены.

Копировать страницуКопировать страницу

Сохраняет 3D-модель в файл в выходном каталоге ComfyUI и создаёт предпросмотр сохранённой сцены. Также передаёт 3D-модель, её размещение в сцене, информацию о камере и размеры вьюпорта дальше в нижестоящие узлы. Если размещение модели или информация о камере не подключены, узел использует значения, сохранённые в состоянии вьюпорта.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| Файл 3D-модели из вышестоящего 3D-узла.| FILE3D| Да| GLB  
GLTF  
FBX  
OBJ  
STL  
USDZ  
Любое значение  
`filename_prefix`| Префикс, используемый для имени сохраняемого файла (по умолчанию: “3d/ComfyUI”).| STRING| Да| Свободный текст  
`viewport_state`| Состояние вьюпорта, содержащее информацию о камере и размещении модели, обычно из узла Load 3D.| LOAD3D| Да| -  
`model_3d_info`| Размещение каждой модели в сцене: позиция, поворот и масштаб (мировое пространство Y-up). Переопределяет размещение модели, сохранённое в `viewport_state`, при подключении.| LOAD3DMODELINFO| Нет| -  
`camera_info`| Информация о камере вьюпорта: позиция, цель взгляда, зум и тип. Переопределяет информацию о камере, сохранённую в `viewport_state`, при подключении.| LOAD3DCAMERA| Нет| -  
`width`| Ширина рендеринга вьюпорта в пикселях (по умолчанию: 1024).| INT| Да| 1 до 4096  
`height`| Высота рендеринга вьюпорта в пикселях (по умолчанию: 1024).| INT| Да| 1 до 4096  
  
Примечание: `model_3d_info` и `camera_info` необязательны. Если какой-либо из этих входов не подключён, узел использует соответствующие значения, сохранённые в `viewport_state`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_3d`| Файл 3D-модели, переданный со входа.| FILE3D  
`model_3d_info`| Размещение каждой модели в сцене: позиция, поворот и масштаб (мировое пространство Y-up).| LOAD3DMODELINFO  
`camera_info`| Информация о камере вьюпорта: позиция, цель взгляда, зум и тип.| LOAD3DCAMERA  
`width`| Значение ширины рендеринга, переданное со входа.| INT  
`height`| Значение высоты рендеринга, переданное со входа.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Save3DAdvanced/ru.md)

* * *

**Source fingerprint (SHA-256):** `27cb15c5cf382e6e5b8164cfd456993404222c61d59edff2d51f9f1c8e47b25f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Save3DAdvanced.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Save3DAdvanced)

[Предпросмотр облака точек](https://docs.comfy.org/ru/built-in-nodes/PreviewPointCloud)[Сохранить Splat](https://docs.comfy.org/ru/built-in-nodes/SaveGaussianSplat)
