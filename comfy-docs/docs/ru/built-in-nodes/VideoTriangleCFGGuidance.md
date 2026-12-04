---
url: https://docs.comfy.org/ru/built-in-nodes/VideoTriangleCFGGuidance/
title: \u041d\u0430\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 Video Triangle CFG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.964367+00:00
---

# Направление Video Triangle CFG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VideoTriangleCFGGuidance/

Guiders

# Направление Video Triangle CFG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VideoTriangleCFGGuidance применяет к видеомодели треугольную схему масштабирования classifier-free guidance (CFG).

Копировать страницуКопировать страницу

Узел VideoTriangleCFGGuidance применяет к видеомодели треугольную схему масштабирования classifier-free guidance (CFG). Он изменяет масштаб кондиционирования с помощью треугольной волны, которая колеблется между `min_cfg` и исходным масштабом кондиционирования модели. Это создаёт динамическую схему управления, которая может помочь улучшить согласованность и качество генерации видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Видеомодель, к которой нужно применить треугольное CFG-управление.| MODEL| Да| -  
`мин_cfg`| Минимальное значение масштаба CFG для треугольной схемы. Этот параметр отображается в расширенном разделе интерфейса узла (по умолчанию: 1.0).| FLOAT| Да| 0.0 - 100.0 (step: 0.5, round: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применённым треугольным CFG-управлением.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoTriangleCFGGuidance/ru.md)

* * *

**Source fingerprint (SHA-256):** `412d84d402f8c9a4852ee7b3f0ca0ab5650658fc26a37d10333a653e92e0294e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VideoTriangleCFGGuidance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VideoTriangleCFGGuidance)

[Направление Video Linear CFG](https://docs.comfy.org/ru/built-in-nodes/VideoLinearCFGGuidance)[Добавить шум](https://docs.comfy.org/ru/built-in-nodes/AddNoise)
