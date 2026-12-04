---
url: https://docs.comfy.org/ru/built-in-nodes/SaveGaussianSplat/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c Splat - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:03.373036+00:00
---

# Сохранить Splat - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveGaussianSplat/

3d

# Сохранить Splat - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел сохраняет файл гауссова сплаттинга 3D в выходной каталог.

Копировать страницуКопировать страницу

Этот узел сохраняет файл гауссова сплаттинга 3D в выходной каталог. Он обрабатывает процесс сохранения файла и предоставляет данные предварительного просмотра для 3D-вьюпорта.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| Файл гауссова сплаттинга 3D.| FILE3D| Да| SplatAny  
PLY  
SPLAT  
SPZ  
KSPLAT  
`filename_prefix`| Префикс для сохраняемого имени файла (по умолчанию: “3d/ComfyUI”).| STRING| Да| Любой допустимый префикс имени файла  
`viewport_state`| Текущее состояние вьюпорта, содержащее информацию о камере и модели.| LOAD3D| Да| -  
`model_3d_info`| Дополнительная информация о 3D-модели для вьюпорта.| LOAD3DMODELINFO| Нет| -  
`camera_info`| Информация о камере для предварительного просмотра во вьюпорте.| LOAD3DCAMERA| Нет| -  
`width`| Ширина предварительного просмотра (по умолчанию: 1024).| INT| Да| от 1 до 4096  
`height`| Высота предварительного просмотра (по умолчанию: 1024).| INT| Да| от 1 до 4096  
  
Примечание: Если `camera_info` или `model_3d_info` не предоставлены, узел использует соответствующие значения из `viewport_state`, когда они доступны.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`model_3d`| Файл 3D-гауссова сплаттинга, сохранённый в выходной каталог.| FILE3D  
`model_3d_info`| Информация о 3D-модели для вьюпорта.| LOAD3DMODELINFO  
`camera_info`| Информация о камере для предварительного просмотра во вьюпорте.| LOAD3DCAMERA  
`width`| Ширина предварительного просмотра.| INT  
`height`| Высота предварительного просмотра.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveGaussianSplat/ru.md)

* * *

**Source fingerprint (SHA-256):** `f2d6b98d2ce1fe11df8ba440b7f46a21e2308966c15daa5ca0bdca7dab1726cc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveGaussianSplat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveGaussianSplat)

[Сохранить 3D (расширенно)](https://docs.comfy.org/ru/built-in-nodes/Save3DAdvanced)[SaveGLB](https://docs.comfy.org/ru/built-in-nodes/SaveGLB)
