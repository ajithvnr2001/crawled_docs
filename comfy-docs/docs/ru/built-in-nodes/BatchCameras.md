---
url: https://docs.comfy.org/ru/built-in-nodes/BatchCameras/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u043a\u0430\u043c\u0435\u0440\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:06.278265+00:00
---

# Объединить камеры - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BatchCameras/

3d

# Объединить камеры - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Объединяет камеры и орбиты камер в один список камер в порядке входов.

Копировать страницуКопировать страницу

Объединяет камеры и орбиты камер в один список камер в порядке входов. Render Mesh и Render Splat рендерят по одному изображению для каждой камеры из списка — именно так создаётся многовидовой рендер.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`камеры`| Расширяемый слот для камер из Create Camera Info, Create Camera Orbit или вьюера. Список камер учитывается как все камеры в нём.| AUTOGROW| Да| от 1 до 50 камер  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`camera_info`| Один список камер, содержащий все входные камеры, в порядке входов.| LOAD3D_CAMERA  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BatchCameras/ru.md)

* * *

**Source fingerprint (SHA-256):** `a5ddae7f539a2d70efc1b156f7b4ec4b219d7cf78544b882f7b8f9538ae9a88d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BatchCameras.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BatchCameras)

[Развёртка UV-сетки](https://docs.comfy.org/ru/built-in-nodes/UnwrapMesh)[Создать файл 3D-анимации](https://docs.comfy.org/ru/built-in-nodes/BuildPoseFile)
