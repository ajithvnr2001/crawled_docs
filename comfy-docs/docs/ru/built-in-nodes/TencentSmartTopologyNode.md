---
url: https://docs.comfy.org/ru/built-in-nodes/TencentSmartTopologyNode/
title: Hunyuan3D: \u0423\u043c\u043d\u0430\u044f \u0442\u043e\u043f\u043e\u043b\u043e\u0433\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:11.305784+00:00
---

# Hunyuan3D: Умная топология - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TencentSmartTopologyNode/

Tencent

# Hunyuan3D: Умная топология - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел выполняет интеллектуальную ретопологию 3D-модели, автоматически создавая новую, более чистую сетку с оптимизированным количеством полигонов.

Копировать страницуКопировать страницу

Этот узел выполняет интеллектуальную ретопологию 3D-модели, автоматически создавая новую, более чистую сетку с оптимизированным количеством полигонов. Он подключается к API Tencent Hunyuan 3D для обработки модели, поддерживая форматы GLB и OBJ размером до 200 МБ. Узел возвращает обработанную модель в формате OBJ.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`3D-модель`| Входная 3D-модель (GLB или OBJ). Файл должен быть в формате GLB или OBJ и не превышать 200 МБ.| FILE3D| Да| -  
`тип полигона`| Тип состава поверхности.| STRING| Да| `"triangle"`  
`"quadrilateral"`  
`уровень граней`| Уровень сокращения полигонов.| STRING| Да| `"medium"`  
`"high"`  
`"low"`  
`seed`| Значение seed управляет повторным запуском узла; результаты недетерминированы независимо от seed. (по умолчанию: 0)| INT| Нет| от 0 до 2147483647  
  
**Примечание:** Параметр `seed` используется для запуска повторного выполнения узла, но конечный результат не гарантирует одинаковый вывод при одинаковом значении seed.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`OBJ`| Обработанная 3D-модель с оптимизированной топологией, возвращаемая в формате OBJ.| FILE3D  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentSmartTopologyNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `13c2dce5f5fbc46a505d0366d8da1c4e762d3a64d11fae1bcceebd510b273f62`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TencentSmartTopologyNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TencentSmartTopologyNode)

[Hunyuan3D: Модель в UV](https://docs.comfy.org/ru/built-in-nodes/TencentModelTo3DUVNode)[Hunyuan3D: Текст в модель (Pro)](https://docs.comfy.org/ru/built-in-nodes/TencentTextToModelNode)
