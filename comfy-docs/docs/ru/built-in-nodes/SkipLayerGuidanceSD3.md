---
url: https://docs.comfy.org/ru/built-in-nodes/SkipLayerGuidanceSD3/
title: \u041f\u0440\u043e\u043f\u0443\u0441\u0442\u0438\u0442\u044c \u0440\u0443\u043a\u043e\u0432\u043e\u0434\u0441\u0442\u0432\u043e \u043f\u043e \u0441\u043b\u043e\u044f\u043c SD3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:07.345379+00:00
---

# Пропустить руководство по слоям SD3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SkipLayerGuidanceSD3/

Guidance

# Пропустить руководство по слоям SD3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SkipLayerGuidanceSD3 улучшает проработку детальной структуры

Копировать страницуКопировать страницу

Узел SkipLayerGuidanceSD3 улучшает проработку детальной структуры, применяя дополнительный набор бесклассового направляющего воздействия (classifier-free guidance) с пропущенными слоями. Эта экспериментальная реализация вдохновлена методом Perturbed Attention Guidance и работает путем избирательного обхода определенных слоев в процессе негативного кондиционирования для улучшения структурных деталей в генерируемом результате.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется направляющее воздействие с пропуском слоев| MODEL| Да| -  
`слои`| Разделенный запятыми список индексов слоев для пропуска (по умолчанию: “7, 8, 9”)| STRING| Да| -  
`масштаб`| Сила эффекта направляющего воздействия с пропуском слоев (по умолчанию: 3.0)| FLOAT| Да| 0.0 - 10.0  
`начальный_процент`| Начальная точка применения направляющего воздействия в процентах от общего числа шагов (по умолчанию: 0.01)| FLOAT| Да| 0.0 - 1.0  
`конечный_процент`| Конечная точка применения направляющего воздействия в процентах от общего числа шагов (по умолчанию: 0.15)| FLOAT| Да| 0.0 - 1.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель с примененным направляющим воздействием с пропуском слоев| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SkipLayerGuidanceSD3/ru.md)

* * *

**Source fingerprint (SHA-256):** `97c8220abd223bd35b4d0274c2b4536ffb6be7954ccd917943905bd22f60c1a5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SkipLayerGuidanceSD3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SkipLayerGuidanceSD3)

[SkipLayerGuidanceDiTSimple](https://docs.comfy.org/ru/built-in-nodes/SkipLayerGuidanceDiTSimple)[Тангенциальное демпфирование CFG](https://docs.comfy.org/ru/built-in-nodes/TCFG)
