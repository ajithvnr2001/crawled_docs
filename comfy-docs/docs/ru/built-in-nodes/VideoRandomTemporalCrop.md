---
url: https://docs.comfy.org/ru/built-in-nodes/VideoRandomTemporalCrop/
title: \u041e\u0431\u0440\u0435\u0437\u043a\u0430 \u0432\u0438\u0434\u0435\u043e (\u0441\u043b\u0443\u0447\u0430\u0439\u043d\u0430\u044f \u043f\u043e \u0432\u0440\u0435\u043c\u0435\u043d\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.735096+00:00
---

# Обрезка видео (случайная по времени) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VideoRandomTemporalCrop/

Transform

# Обрезка видео (случайная по времени) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

* * *

Копировать страницуКопировать страницу

* * *

Случайное обрезание непрерывного диапазона кадров из входного видео. Длина обрезки управляется параметром `length`, а начальная позиция выбирается с помощью случайного зерна. Узел работает лениво, то есть не обрабатывает всё видео до тех пор, пока выходные данные не будут использованы далее по цепочке.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Входное видео.| VIDEO| Да| –  
`длина`| Количество кадров для сохранения. (по умолчанию: 16)| INT| Да| мин. 1, макс. 99999  
`seed`| Случайное зерно. (по умолчанию: 0)| INT| Да| мин. 0, макс. 0xFFFFFFFFFFFFFFFF  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`видео`| Обрезанное видео (ленивое).| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoRandomTemporalCrop/ru.md)

* * *

**Source fingerprint (SHA-256):** `8249feb5ac3607fcabf3de0ec4d2eb90ab4aa46c18613040c341b825c9db1b1e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VideoRandomTemporalCrop.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VideoRandomTemporalCrop)

[LTXVPreprocess](https://docs.comfy.org/ru/built-in-nodes/LTXVPreprocess)[Обрезка видео (по времени)](https://docs.comfy.org/ru/built-in-nodes/VideoTemporalCrop)
