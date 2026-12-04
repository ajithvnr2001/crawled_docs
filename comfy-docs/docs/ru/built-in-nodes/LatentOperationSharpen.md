---
url: https://docs.comfy.org/ru/built-in-nodes/LatentOperationSharpen/
title: \u041e\u043f\u0435\u0440\u0430\u0446\u0438\u044f \u043b\u0430\u0442\u0435\u043d\u0442\u0430: \u0440\u0435\u0437\u043a\u043e\u0441\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:35.625437+00:00
---

# Операция латента: резкость - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LatentOperationSharpen/

Operations

# Операция латента: резкость - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LatentOperationSharpen создаёт операцию повышения резкости для латентных представлений с использованием ядра на основе гауссовой функции.

Копировать страницуКопировать страницу

Узел LatentOperationSharpen создаёт операцию повышения резкости для латентных представлений с использованием ядра на основе гауссовой функции. Он нормализует латентные данные, применяет пользовательское ядро повышения резкости через свёртку, а затем восстанавливает исходную яркость, что улучшает детали и края в представлении латентного пространства.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`радиус_резкости`| Радиус ядра повышения резкости, который управляет размером области, используемой для повышения резкости (по умолчанию: 9)| INT| Да| 1-31  
`сигма`| Стандартное отклонение гауссова ядра, используемого для построения ядра повышения резкости (по умолчанию: 1.0)| FLOAT| Да| 0.1-10.0  
`альфа`| Коэффициент интенсивности повышения резкости; более высокие значения дают более сильный эффект повышения резкости (по умолчанию: 0.1)| FLOAT| Да| 0.0-5.0  
  
Все три входа являются расширенными параметрами и имеют значения по умолчанию, поэтому узел можно использовать без их изменения. Этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`operation`| Возвращает операцию повышения резкости, которую можно применить к латентным данным| LATENT_OPERATION  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentOperationSharpen/ru.md)

* * *

**Source fingerprint (SHA-256):** `8f49b7e47d35547a7169e9ec209328adbe084ee861ac26b9f26e4e644ac14d6d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LatentOperationSharpen.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LatentOperationSharpen)

[Смешивание операций с латентом](https://docs.comfy.org/ru/built-in-nodes/LatentOperationBlend)[Операция латента: тональная карта Рейнхарда](https://docs.comfy.org/ru/built-in-nodes/LatentOperationTonemapReinhard)
