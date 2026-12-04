---
url: https://docs.comfy.org/ru/built-in-nodes/LatentOperationTonemapReinhard/
title: \u041e\u043f\u0435\u0440\u0430\u0446\u0438\u044f \u043b\u0430\u0442\u0435\u043d\u0442\u0430: \u0442\u043e\u043d\u0430\u043b\u044c\u043d\u0430\u044f \u043a\u0430\u0440\u0442\u0430 \u0420\u0435\u0439\u043d\u0445\u0430\u0440\u0434\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.677501+00:00
---

# Операция латента: тональная карта Рейнхарда - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentOperationTonemapReinhard/

Operations

# Операция латента: тональная карта Рейнхарда - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создает латентную операцию, которая применяет тональную компрессию Reinhard к латентным векторам.

Копировать страницуКопировать страницу

Этот узел создает латентную операцию, которая применяет тональную компрессию Reinhard к латентным векторам. Он нормализует каждый латентный вектор, измеряет общее распределение величины (среднее и стандартное отклонение), а затем сжимает экстремальные величины с помощью кривой Reinhard, при этом общая сила контролируется множителем. Узел помечен как экспериментальный (также доступен для поиска как “hdr latent”).

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`множитель`| Управляет интенсивностью эффекта тональной компрессии (по умолчанию: 1.0)| FLOAT| Да| 0.0 до 100.0 (шаг 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`operation`| Возвращает операцию тональной компрессии, которую можно применить к латентным векторам| LATENT_OPERATION  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentOperationTonemapReinhard/ru.md)

* * *

**Source fingerprint (SHA-256):** `19d58c288967ab27eb1e84e60bc35a6d6c8b4e643168de689132396ae0ee3cbe`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentOperationTonemapReinhard.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentOperationTonemapReinhard)

[Операция латента: резкость](https://docs.comfy.org/ru/built-in-nodes/LatentOperationSharpen)[Добавить латент](https://docs.comfy.org/ru/built-in-nodes/LatentAdd)
