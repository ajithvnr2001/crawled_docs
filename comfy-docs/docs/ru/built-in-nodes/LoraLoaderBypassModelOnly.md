---
url: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypassModelOnly/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u043a\u0430 LoRA (\u041e\u0431\u0445\u043e\u0434, \u0442\u043e\u043b\u044c\u043a\u043e \u043c\u043e\u0434\u0435\u043b\u044c) (\u0434\u043b\u044f \u043e\u0442\u043b\u0430\u0434\u043a\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.336460+00:00
---

# Загрузка LoRA (Обход, только модель) (для отладки) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypassModelOnly/

Loaders

# Загрузка LoRA (Обход, только модель) (для отладки) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет LoRA (низкоранговую адаптацию) к модели для изменения её поведения, но затрагивает только сам компонент модели.

Копировать страницуКопировать страницу

Этот узел применяет LoRA (низкоранговую адаптацию) к модели для изменения её поведения, но затрагивает только сам компонент модели. Он загружает указанный файл LoRA и корректирует веса модели с заданной силой, оставляя другие компоненты, такие как текстовый энкодер CLIP, без изменений.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Базовая модель, к которой будут применены корректировки LoRA.| MODEL| Да| -  
`lora_name`| Имя файла LoRA для загрузки и применения. Варианты заполняются из файлов в каталоге `loras`.| STRING| Да| (Список доступных файлов LoRA)  
`strength_model`| Сила влияния LoRA на веса модели. Положительное значение применяет LoRA, отрицательное — инвертирует её, а значение 0 не оказывает эффекта (по умолчанию: 1.0).| FLOAT| Да| -100.0 до 100.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применёнными к её весам корректировками LoRA.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraLoaderBypassModelOnly/ru.md)

* * *

**Source fingerprint (SHA-256):** `e0e1ad2d6481a1b9771d7eae833ffab0737a967d4af6e57b946d1b2223fe45bf`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoraLoaderBypassModelOnly.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoraLoaderBypassModelOnly)

[Загрузка LoRA (Обход) (для отладки)](https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypass)[Загрузить модель LoRA](https://docs.comfy.org/ru/built-in-nodes/LoraModelLoader)
