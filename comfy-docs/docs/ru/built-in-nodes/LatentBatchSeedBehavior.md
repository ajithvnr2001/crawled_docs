---
url: https://docs.comfy.org/ru/built-in-nodes/LatentBatchSeedBehavior/
title: \u041f\u043e\u0432\u0435\u0434\u0435\u043d\u0438\u0435 \u0441\u0438\u0434\u0430 \u043f\u0430\u0440\u0442\u0438\u0438 \u043b\u0430\u0442\u0435\u043d\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:34.809655+00:00
---

# Поведение сида партии латентов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentBatchSeedBehavior/

Advanced

# Поведение сида партии латентов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentBatchSeedBehavior предназначен для изменения поведения сида (seed) в пакете латентных образцов.

Копировать страницуКопировать страницу

Узел `LatentBatchSeedBehavior` предназначен для изменения поведения сида (seed) в пакете латентных образцов. Он позволяет либо рандомизировать, либо фиксировать сид в рамках пакета, тем самым влияя на процесс генерации: либо внося вариативность, либо обеспечивая единообразие в создаваемых результатах.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`образцы`| Параметр ‘samples’ представляет собой пакет латентных образцов для обработки. Его модификация зависит от выбранного поведения сида, что влияет на единообразие или вариативность создаваемых результатов.| `LATENT`  
`поведение_сида`| Параметр ‘seed_behavior’ определяет, должен ли сид для пакета латентных образцов быть рандомизированным или фиксированным. Этот выбор существенно влияет на процесс генерации, либо внося вариативность, либо обеспечивая единообразие в рамках пакета.| COMBO[STRING]  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`latent`| На выходе получается модифицированная версия входных латентных образцов с корректировками, выполненными на основе заданного поведения сида. Выходные данные либо сохраняют, либо изменяют индекс пакета, чтобы отразить выбранное поведение сида.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentBatchSeedBehavior/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentBatchSeedBehavior.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentBatchSeedBehavior)

[Добавить латент](https://docs.comfy.org/ru/built-in-nodes/LatentAdd)[Объединение латентов](https://docs.comfy.org/ru/built-in-nodes/LatentConcat)
