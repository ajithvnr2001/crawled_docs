---
url: https://docs.comfy.org/ru/built-in-nodes/FreSca/
title: FreSca - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.588354+00:00
---

# FreSca - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FreSca/

Experimental

# FreSca - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел FreSca применяет частотно-зависимое масштабирование к направляющему сигналу (guidance) в процессе семплирования.

Копировать страницуКопировать страницу

Узел FreSca применяет частотно-зависимое масштабирование к направляющему сигналу (guidance) в процессе семплирования. Он разделяет направляющий сигнал на низкочастотные и высокочастотные компоненты с помощью фильтрации Фурье, затем применяет различные коэффициенты масштабирования к каждому частотному диапазону перед их повторным объединением. Это позволяет более тонко контролировать влияние направляющего сигнала на различные аспекты генерируемого результата.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, к которой применяется частотное масштабирование| MODEL| Да| -  
`scale_low`| Коэффициент масштабирования для низкочастотных компонентов (по умолчанию: 1.0)| FLOAT| Нет| 0 - 10  
`scale_high`| Коэффициент масштабирования для высокочастотных компонентов (по умолчанию: 1.25)| FLOAT| Нет| 0 - 10  
`freq_cutoff`| Количество частотных индексов вокруг центра, считающихся низкочастотными (по умолчанию: 20)| INT| Нет| 1 - 10000  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с частотно-зависимым масштабированием, применённым к её функции направляющего сигнала| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FreSca/ru.md)

* * *

**Source fingerprint (SHA-256):** `254a28847e082739f80c9637d9657ef618d40db1862b6856c1cda22436438ded`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FreSca.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FreSca)

[Flux KV Cache](https://docs.comfy.org/ru/built-in-nodes/FluxKVCache)[Смешивание латентов](https://docs.comfy.org/ru/built-in-nodes/LatentBlend)
