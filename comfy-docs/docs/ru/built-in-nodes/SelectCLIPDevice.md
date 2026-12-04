---
url: https://docs.comfy.org/ru/built-in-nodes/SelectCLIPDevice/
title: \u0412\u044b\u0431\u043e\u0440 \u0443\u0441\u0442\u0440\u043e\u0439\u0441\u0442\u0432\u0430 \u0434\u043b\u044f CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.480005+00:00
---

# Выбор устройства для CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SelectCLIPDevice/

Multigpu

# Выбор устройства для CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Select CLIP Device позволяет выбрать устройство (ЦП или конкретный ГП), на котором будет работать текстовый кодировщик CLIP.

Копировать страницуКопировать страницу

## Обзор

Узел Select CLIP Device позволяет выбрать устройство (ЦП или конкретный ГП), на котором будет работать текстовый кодировщик CLIP. По умолчанию устройство назначается загрузчиком модели, но вы можете переопределить его, чтобы использовать ЦП или конкретный ГП. Если запрошенное устройство отсутствует на вашем компьютере, узел просто передает CLIP без изменений и выводит сообщение в журнал, не вызывая ошибки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Текстовый кодировщик CLIP для назначения на конкретное устройство.| CLIP| Да|   
`device`| Устройство для размещения текстового кодировщика CLIP. `"default"` восстанавливает устройство, назначенное загрузчиком. `"cpu"` закрепляет как устройство загрузки, так и выгрузки на ЦП. `"gpu:N"` закрепляет устройство загрузки на N-м доступном ГП (по умолчанию: `"default"`).| COMBO| Да| `"default"`  
`"cpu"`  
`"gpu:0"`  
`"gpu:1"`  
`"gpu:2"`  
`"gpu:3"`  
`"gpu:4"`  
`"gpu:5"`  
`"gpu:6"`  
`"gpu:7"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`clip`| Текстовый кодировщик CLIP, назначенный на выбранное устройство, или исходный CLIP, переданный без изменений, если запрошенное устройство недоступно.| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SelectCLIPDevice/ru.md)

* * *

**Source fingerprint (SHA-256):** `92af94d9f5eea27095cc008debdf7339d26888a0e2cc8bd71ae9c9ba8718eb01`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SelectCLIPDevice.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SelectCLIPDevice)

[Мульти-GPU разделение CFG](https://docs.comfy.org/ru/built-in-nodes/MultiGPU_WorkUnits)[Выбор устройства для модели](https://docs.comfy.org/ru/built-in-nodes/SelectModelDevice)
