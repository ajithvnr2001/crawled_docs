---
url: https://docs.comfy.org/ru/built-in-nodes/GetICLoRAParameters/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u043f\u0430\u0440\u0430\u043c\u0435\u0442\u0440\u044b IC-LoRA - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.310951+00:00
---

# Получить параметры IC-LoRA - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetICLoRAParameters/

Ltxv

# Получить параметры IC-LoRA - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел считывает метаданные из модели, загруженной с помощью LoRA, для извлечения параметров IC-LoRA

Копировать страницуКопировать страницу

Этот узел считывает метаданные из модели, загруженной с помощью LoRA, для извлечения параметров IC-LoRA, таких как коэффициент уменьшения эталонного изображения. Он выводит эти параметры в виде структурированного объекта, который можно подключить к узлу LTXVAddGuide, если LoRA требует особой обработки направляющих.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`iclora_model`| Прямой выход из LoRA Loader для конкретной IC-LoRA, из которой нужно извлечь метаданные.| MODEL| Да| N/A  
  
Примечание: Если в метаданных LoRA отсутствует запись `reference_downscale_factor`, узел выводит значение по умолчанию 1. Если запись присутствует, коэффициент округляется и устанавливается на минимальное значение 1.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`iclora_parameters`| Параметры IC-LoRA, извлечённые из метаданных LoRA (например, `reference_downscale_factor`). Подключите к LTXVAddGuide, если LoRA требует особой обработки направляющих.| IC_LORA_PARAMETERS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetICLoRAParameters/ru.md)

* * *

**Source fingerprint (SHA-256):** `5f6becad0c7673b8cde1e099bd7ba5be7106da958b8967f8e693ba2a704baaef`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetICLoRAParameters.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetICLoRAParameters)

[LotusConditioning](https://docs.comfy.org/ru/built-in-nodes/LotusConditioning)[LTXV Добавить сгенерированные ключевые кадры](https://docs.comfy.org/ru/built-in-nodes/LTXVAddGeneratedKeyframes)
