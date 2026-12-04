---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingStableCascade/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.206525+00:00
---

# Выборка модели Stable Cascade - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingStableCascade/

Stable Cascade

# Выборка модели Stable Cascade - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSamplingStableCascade применяет настройки сэмплирования Stable Cascade к модели, применяя значение shift к параметрам сэмплирования.

Копировать страницуКопировать страницу

Узел ModelSamplingStableCascade применяет настройки сэмплирования Stable Cascade к модели, применяя значение shift к параметрам сэмплирования. Он возвращает пропатченную копию входной модели с пользовательской конфигурацией сэмплирования Stable Cascade, оставляя исходную модель без изменений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Входная модель, к которой применяются настройки сэмплирования Stable Cascade| MODEL| Да| -  
`сдвиг`| Значение shift, применяемое к параметрам сэмплирования (по умолчанию: 2.0)| FLOAT| Да| 0.0 - 100.0 (шаг 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применёнными настройками сэмплирования Stable Cascade| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingStableCascade/ru.md)

* * *

**Source fingerprint (SHA-256):** `358681a7c698d4335cde60780d5a8b134b75df4ea40102bf51544c53bbb08c42`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingStableCascade.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingStableCascade)

[Параметры сэмплирования SenseNova](https://docs.comfy.org/ru/built-in-nodes/SenseNovaSamplingOptions)[Выборка модели SD3](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingSD3)
