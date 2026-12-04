---
url: https://docs.comfy.org/ru/built-in-nodes/Video Slice/
title: \u0412\u0438\u0434\u0435\u043e\u0444\u0440\u0430\u0433\u043c\u0435\u043d\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.297329+00:00
---

# Видеофрагмент - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Video Slice/

Video

# Видеофрагмент - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Video Slice позволяет извлечь определённый сегмент из видео.

Копировать страницуКопировать страницу

Узел Video Slice позволяет извлечь определённый сегмент из видео. Вы можете задать время начала и длительность, чтобы обрезать видео, или просто пропустить начальные кадры. Если запрошенная длительность превышает оставшуюся часть видео, узел может либо вернуть доступный фрагмент, либо вызвать ошибку.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`видео`| Входное видео для нарезки.| VIDEO| Да| -  
`время начала`| Время начала в секундах (по умолчанию: 0.0).| FLOAT| Да| -1e5 до 1e5  
`длительность`| Длительность в секундах, или 0 для неограниченной длительности (по умолчанию: 0.0).| FLOAT| Да| 0.0 и выше  
`строгая длительность`| Если True, то при невозможности указанной длительности будет вызвана ошибка (по умолчанию: False).| BOOLEAN| Да| -  
  
**Примечание:** Если видео не может быть нарезано для заданных `start_time` и `duration`, узел вызывает ошибку. Когда `strict_duration` равно False, узел возвращает доступную часть видео, если запрошенная длительность превышает оставшуюся длину; когда True — вместо этого вызывает ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Обрезанный сегмент видео.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](<https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Video> Slice/ru.md)

* * *

**Source fingerprint (SHA-256):** `439b76528742c1fbe230eee9502e945847ae99a58a9bd81a7a7dc3b20e15d450`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Video%20Slice.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Video%20Slice)

[SaveWEBM](https://docs.comfy.org/ru/built-in-nodes/SaveWEBM)[Обрезка видео](https://docs.comfy.org/ru/built-in-nodes/VideoCrop)
