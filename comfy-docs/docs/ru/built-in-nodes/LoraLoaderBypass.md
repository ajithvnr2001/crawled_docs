---
url: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypass/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u043a\u0430 LoRA (\u041e\u0431\u0445\u043e\u0434) (\u0434\u043b\u044f \u043e\u0442\u043b\u0430\u0434\u043a\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.638475+00:00
---

# Загрузка LoRA (Обход) (для отладки) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypass/

Loaders

# Загрузка LoRA (Обход) (для отладки) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoraLoaderBypass применяет LoRA (Low-Rank Adaptation) к диффузионной модели и CLIP-модели в специальном режиме «bypass».

Копировать страницуКопировать страницу

Узел LoraLoaderBypass применяет LoRA (Low-Rank Adaptation) к диффузионной модели и CLIP-модели в специальном режиме «bypass». В отличие от стандартного загрузчика LoRA, этот метод не изменяет постоянно веса базовой модели. Вместо этого он вычисляет результат, добавляя вклад LoRA к обычному прямому проходу модели, что полезно для обучения или при работе с моделями, веса которых выгружены.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Диффузионная модель, к которой будет применена LoRA.| MODEL| Да| -  
`clip`| CLIP-модель, к которой будет применена LoRA.| CLIP| Да| -  
`lora_name`| Имя LoRA. Доступные файлы LoRA загружаются из папки `loras`.| COMBO| Да| Список доступных файлов LoRA  
`strength_model`| Насколько сильно изменить диффузионную модель. Значение может быть отрицательным (по умолчанию: 1.0).| FLOAT| Да| от -100.0 до 100.0 (шаг: 0.01)  
`strength_clip`| Насколько сильно изменить CLIP-модель. Значение может быть отрицательным (по умолчанию: 1.0).| FLOAT| Да| от -100.0 до 100.0 (шаг: 0.01)  
  
**Примечание:** Если для `strength_model` и `strength_clip` установлено значение 0, узел возвращает исходные, неизменённые входы `model` и `clip` без обработки. **Примечание:** Выбранный файл LoRA кэшируется после первой загрузки. Он повторно считывается с диска только при выборе другого `lora_name`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Изменённая диффузионная модель.| MODEL  
`CLIP`| Изменённая CLIP-модель.| CLIP  
  
**Примечание:** Этот узел помечен как экспериментальный.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraLoaderBypass/ru.md)

* * *

**Source fingerprint (SHA-256):** `025f0638a6690a53b1a6c4548dac24fb7e7f26e04ff4b1c88d29b061430037a8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoraLoaderBypass.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoraLoaderBypass)

[Загрузить MoGe модель](https://docs.comfy.org/ru/built-in-nodes/LoadMoGeModel)[Загрузка LoRA (Обход, только модель) (для отладки)](https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypassModelOnly)
