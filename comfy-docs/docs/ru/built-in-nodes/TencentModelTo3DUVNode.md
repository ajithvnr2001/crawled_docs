---
url: https://docs.comfy.org/ru/built-in-nodes/TencentModelTo3DUVNode/
title: Hunyuan3D: \u041c\u043e\u0434\u0435\u043b\u044c \u0432 UV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:11.204682+00:00
---

# Hunyuan3D: Модель в UV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TencentModelTo3DUVNode/

Tencent

# Hunyuan3D: Модель в UV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для выполнения UV-развертки 3D-модели.

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для выполнения UV-развертки 3D-модели. Он принимает файл 3D-модели на вход, отправляет его в API для обработки и возвращает обработанную модель в форматах OBJ и FBX вместе с сгенерированным UV-текстурным изображением. Входная модель должна содержать менее 30 000 полигонов.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`3D-модель`| Входная 3D-модель (GLB, OBJ или FBX). Модель должна содержать менее 30 000 полигонов.| FILE3D| Да| GLB  
OBJ  
FBX  
`seed`| Значение зерна (по умолчанию: 1). Управляет необходимостью повторного запуска узла, однако результаты остаются недетерминированными независимо от значения зерна.| INT| Нет| от 0 до 2147483647  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`OBJ`| Обработанный файл 3D-модели в формате OBJ.| FILE3D  
`FBX`| Обработанный файл 3D-модели в формате FBX.| FILE3D  
`uv_image`| Сгенерированное UV-текстурное изображение.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentModelTo3DUVNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `16bf094cfc3146e9d302d73862d2080b94c5aa2d575221d3c8316a3cf69fc5e1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TencentModelTo3DUVNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TencentModelTo3DUVNode)

[Hunyuan3D: Изображение(я) в модель (Pro)](https://docs.comfy.org/ru/built-in-nodes/TencentImageToModelNode)[Hunyuan3D: Умная топология](https://docs.comfy.org/ru/built-in-nodes/TencentSmartTopologyNode)
