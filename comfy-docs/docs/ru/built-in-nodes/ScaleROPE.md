---
url: https://docs.comfy.org/ru/built-in-nodes/ScaleROPE/
title: ScaleROPE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.544170+00:00
---

# ScaleROPE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ScaleROPE/

Patch

# ScaleROPE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ScaleROPE позволяет изменять вращательное позиционное кодирование (ROPE) модели

Копировать страницуКопировать страницу

Узел ScaleROPE позволяет изменять вращательное позиционное кодирование (ROPE) модели, применяя отдельные коэффициенты масштабирования и сдвига к её компонентам X, Y и T (время). Это продвинутый экспериментальный узел, используемый для настройки поведения позиционного кодирования модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, параметры ROPE которой будут изменены.| MODEL| Да| -  
`масштаб_x`| Коэффициент масштабирования, применяемый к компоненту X кодирования ROPE (по умолчанию: 1.0).| FLOAT| Да| 0.0 - 100.0 (шаг: 0.1)  
`сдвиг_x`| Величина сдвига, применяемая к компоненту X кодирования ROPE (по умолчанию: 0.0).| FLOAT| Да| -256.0 - 256.0 (шаг: 0.1)  
`масштаб_y`| Коэффициент масштабирования, применяемый к компоненту Y кодирования ROPE (по умолчанию: 1.0).| FLOAT| Да| 0.0 - 100.0 (шаг: 0.1)  
`сдвиг_y`| Величина сдвига, применяемая к компоненту Y кодирования ROPE (по умолчанию: 0.0).| FLOAT| Да| -256.0 - 256.0 (шаг: 0.1)  
`масштаб_t`| Коэффициент масштабирования, применяемый к компоненту T (время) кодирования ROPE (по умолчанию: 1.0).| FLOAT| Да| 0.0 - 100.0 (шаг: 0.1)  
`сдвиг_t`| Величина сдвига, применяемая к компоненту T (время) кодирования ROPE (по умолчанию: 0.0).| FLOAT| Да| -256.0 - 256.0 (шаг: 0.1)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модель с применёнными новыми параметрами масштабирования и сдвига ROPE.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ScaleROPE/ru.md)

* * *

**Source fingerprint (SHA-256):** `5d5ab0182b78c8c12ceaf44685a91e666ce15fa099fd194e3605bbdb9cc3c961`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ScaleROPE.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ScaleROPE)

[Масштабировать CFG](https://docs.comfy.org/ru/built-in-nodes/RescaleCFG)[Применить Fun ControlNet](https://docs.comfy.org/ru/built-in-nodes/ZImageFunControlnet)
