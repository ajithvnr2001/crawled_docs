---
url: https://docs.comfy.org/ru/built-in-nodes/TomePatchModel/
title: \u041c\u043e\u0434\u0435\u043b\u044c \u043f\u0430\u0442\u0447\u0430 Tome - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:12.943749+00:00
---

# Модель патча Tome - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TomePatchModel/

Unet

# Модель патча Tome - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

TomePatchModel применяет Token Merging (ToMe) к диффузионной модели, чтобы снизить вычислительные затраты при инференсе.

Копировать страницуКопировать страницу

TomePatchModel применяет Token Merging (ToMe) к диффузионной модели, чтобы снизить вычислительные затраты при инференсе. Он работает путём объединения похожих токенов внутри механизма внимания модели, поэтому модель обрабатывает меньше токенов, сохраняя качество вывода практически неизменным.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Диффузионная модель, к которой применяется объединение токенов| MODEL| Да| -  
`соотношение`| Доля токенов для объединения (по умолчанию: 0.3). Более высокие значения объединяют больше токенов, что может дать большее ускорение, но потенциально снизить качество.| FLOAT| Да| 0.0 - 1.0  
  
Примечание: Если количество токенов в блоке внимания достаточно мало и понижающая дискретизация не требуется, функции объединения заменяются на no-op, и модель для этого блока работает без изменений.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применённым объединением токенов| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TomePatchModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `1202c0df17f357440cd156fa0920f70c18a318e32c41dc04cecff11613f0072f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TomePatchModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TomePatchModel)

[TSR - Временное перемасштабирование оценки](https://docs.comfy.org/ru/built-in-nodes/TemporalScoreRescaling)[Контекстные окна WAN (ручная настройка)](https://docs.comfy.org/ru/built-in-nodes/WanContextWindowsManual)
