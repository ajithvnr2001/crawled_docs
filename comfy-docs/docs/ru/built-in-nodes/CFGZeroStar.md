---
url: https://docs.comfy.org/ru/built-in-nodes/CFGZeroStar/
title: CFGZeroStar - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.666648+00:00
---

# CFGZeroStar - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CFGZeroStar/

Guidance

# CFGZeroStar - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CFGZeroStar применяет специализированную технику масштабирования направляющего сигнала к диффузионным моделям.

Копировать страницуКопировать страницу

Узел CFGZeroStar применяет специализированную технику масштабирования направляющего сигнала к диффузионным моделям. Он модифицирует процесс бесклассового направляющего сигнала путем вычисления оптимизированного коэффициента масштабирования на основе разницы между условными и безусловными предсказаниями. Данный подход корректирует итоговый вывод, обеспечивая расширенный контроль над процессом генерации при сохранении стабильности модели.

## Входные параметры

Параметр| Описание| Тип данных| Тип входа| По умолчанию| Диапазон  
---|---|---|---|---|---  
`model`| Диффузионная модель, к которой применяется техника масштабирования направляющего сигнала CFGZeroStar| MODEL| Да| -| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`patched_model`| Модифицированная модель с примененным масштабированием направляющего сигнала CFGZeroStar| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CFGZeroStar/ru.md)

* * *

**Source fingerprint (SHA-256):** `1f5fcd1377c64609e28d85e453aaaa0bcc8f3ac322b7b7240f34f71aa113562a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CFGZeroStar.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CFGZeroStar)

[CFGNorm](https://docs.comfy.org/ru/built-in-nodes/CFGNorm)[LTXV Modality Guidance (A/V coupling)](https://docs.comfy.org/ru/built-in-nodes/LTXVModalityGuidance)
