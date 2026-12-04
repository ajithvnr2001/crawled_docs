---
url: https://docs.comfy.org/ru/built-in-nodes/VideoFrameSample/
title: \u0412\u044b\u0431\u043e\u0440 \u043a\u0430\u0434\u0440\u0430 \u0438\u0437 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.528683+00:00
---

# Выбор кадра из видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VideoFrameSample/

Video

# Выбор кадра из видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VideoFrameSample извлекает фиксированное количество кадров из видео, используя одну из четырёх стратегий.

Копировать страницуКопировать страницу

Узел `VideoFrameSample` извлекает фиксированное количество кадров из видео, используя одну из четырёх стратегий. Для смежных стратегий «head» и «tail» выходом является ленивая ссылка на видео (кадры не декодируются); для несмежных стратегий «uniform» и «random» декодируются только выбранные кадры.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Входное видео.| VIDEO| Да| –  
`количество_кадров`| Количество кадров для выборки (по умолчанию: 16).| INT| Да| 1 – 9999  
`стратегия`| uniform: равномерно распределенные, head: первые N, tail: последние N, random: случайная сортировка (по умолчанию: “uniform”).| COMBO| Да| ”uniform"  
"head"  
"tail"  
"random”  
`seed`| Случайное зерно, используется только со стратегией “random” (по умолчанию: 0).| INT| Да| 0 – 18446744073709551615  
  
  * Значение `num_frames` автоматически ограничивается общим количеством кадров входного видео.
  * Параметр `seed` не действует, если `strategy` не установлена в `"random"`.
  * Когда `strategy` равен `"uniform"` и `num_frames` равен 1, выбирается средний кадр видео.
  * Нераспознанное значение `strategy` вызывает ошибку.



## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`видео`| Выбранное видео.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoFrameSample/ru.md)

* * *

**Source fingerprint (SHA-256):** `727504a9cf7fe5505c33da071cb8f21a38e1b7c0f964c5da172d9cedfc2f2300`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VideoFrameSample.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VideoFrameSample)

[Обрезка видео](https://docs.comfy.org/ru/built-in-nodes/VideoCrop)[Обрезка видео (расширенная)](https://docs.comfy.org/ru/built-in-nodes/VideoTrim)
