---
url: https://docs.comfy.org/ru/built-in-nodes/CFGOverride/
title: \u041f\u0435\u0440\u0435\u043e\u043f\u0440\u0435\u0434\u0435\u043b\u0435\u043d\u0438\u0435 CFG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:10.948478+00:00
---

# Переопределение CFG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CFGOverride/

Guiders

# Переопределение CFG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CFG Override переопределяет масштаб CFG (Classifier-Free Guidance) на фиксированное значение в процентном (sigma) диапазоне процесса сэмплирования.

Копировать страницуКопировать страницу

Узел CFG Override переопределяет масштаб CFG (Classifier-Free Guidance) на фиксированное значение в процентном (sigma) диапазоне процесса сэмплирования. Если используется несколько узлов CFG Override, на пересекающихся диапазонах приоритет имеет переопределение, ближайшее к сэмплеру.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется переопределение CFG.| MODEL| Да|   
`cfg`| Фиксированное значение масштаба CFG, используемое в течение диапазона переопределения. По умолчанию: 1.0.| FLOAT| Да| 0.0 до 100.0 (шаг: 0.1)  
`начальный_процент`| Начальная точка диапазона переопределения в процентах от процесса сэмплирования. По умолчанию: 0.0.| FLOAT| Да| 0.0 до 1.0 (шаг: 0.001)  
`конечный_процент`| Конечная точка диапазона переопределения в процентах от процесса сэмплирования. По умолчанию: 1.0.| FLOAT| Да| 0.0 до 1.0 (шаг: 0.001)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модель с применённой обёрткой переопределения CFG.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CFGOverride/ru.md)

* * *

**Source fingerprint (SHA-256):** `94c7d3751d90b42479f9cec4bdb3c95eeda405f51224f85d313ff12ec071ec58`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CFGOverride.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CFGOverride)

[CFG Гид](https://docs.comfy.org/ru/built-in-nodes/CFGGuider)[Двойной CFG Гид](https://docs.comfy.org/ru/built-in-nodes/DualCFGGuider)
