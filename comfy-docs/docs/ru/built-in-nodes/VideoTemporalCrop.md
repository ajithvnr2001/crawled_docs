---
url: https://docs.comfy.org/ru/built-in-nodes/VideoTemporalCrop/
title: \u041e\u0431\u0440\u0435\u0437\u043a\u0430 \u0432\u0438\u0434\u0435\u043e (\u043f\u043e \u0432\u0440\u0435\u043c\u0435\u043d\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.259968+00:00
---

# Обрезка видео (по времени) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VideoTemporalCrop/

Transform

# Обрезка видео (по времени) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обрезает непрерывный диапазон кадров из видео.

Копировать страницуКопировать страницу

Этот узел обрезает непрерывный диапазон кадров из видео. Он работает полностью «ленивым» образом, то есть обрабатывает только выбранную часть видео по мере необходимости на последующих этапах рабочего процесса.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Входное видео.| VIDEO| Да| –  
`начальный_кадр`| Индекс начального кадра (по умолчанию: 0).| INT| Да| от 0 до 99999  
`длина`| Количество сохраняемых кадров (по умолчанию: 16).| INT| Да| от 1 до 99999  
Примечание: `start_frame` ограничен последним кадром видео, а `length` уменьшается, если он выходит за пределы доступных кадров.| | | |   
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`видео`| Обрезанное видео (ленивое).| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoTemporalCrop/ru.md)

* * *

**Source fingerprint (SHA-256):** `1d28a55399c9fe7ca47f0aaa872751ac89c5419a6f6be6636fbf7f020a02749d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VideoTemporalCrop.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VideoTemporalCrop)

[Обрезка видео (случайная по времени)](https://docs.comfy.org/ru/built-in-nodes/VideoRandomTemporalCrop)[Объединение видео](https://docs.comfy.org/ru/built-in-nodes/ConcatenateVideo)
