---
url: https://docs.comfy.org/ru/built-in-nodes/TrimAudioDuration/
title: \u041e\u0431\u0440\u0435\u0437\u043a\u0430 \u0434\u043b\u0438\u0442\u0435\u043b\u044c\u043d\u043e\u0441\u0442\u0438 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:13.748321+00:00
---

# Обрезка длительности аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TrimAudioDuration/

аудио

# Обрезка длительности аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел TrimAudioDuration позволяет вырезать определённый временной сегмент из аудиофайла.

Копировать страницуКопировать страницу

Узел TrimAudioDuration позволяет вырезать определённый временной сегмент из аудиофайла. Вы можете указать момент начала обрезки и продолжительность результирующего аудиоклипа. Узел работает путём преобразования временных значений в позиции аудиокадров и извлечения соответствующей части аудиоволны.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Входной аудиосигнал, подлежащий обрезке| AUDIO| Да| -  
`start_index`| Время начала в секундах, может быть отрицательным для отсчёта от конца (поддерживает доли секунд). По умолчанию: 0.0| FLOAT| Да| от -0xffffffffffffffff до 0xffffffffffffffff  
`duration`| Продолжительность в секундах. По умолчанию: 60.0| FLOAT| Да| от 0.0 до 0xffffffffffffffff  
  
**Примечание:** Время начала должно быть меньше времени окончания и находиться в пределах длины аудио. Отрицательные значения начала отсчитываются назад от конца аудио. Если время начала отрицательное, оно преобразуется в позицию кадра, отсчитываемую от конца аудио. Начальный и конечный кадры ограничиваются границами аудио.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`аудио`| Обрезанный аудиосегмент с указанным временем начала и продолжительностью| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TrimAudioDuration/ru.md)

* * *

**Source fingerprint (SHA-256):** `695a9fe11fa086a317f94823e066688705e9f911cd6cfc5857596ff31dd539ed`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TrimAudioDuration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TrimAudioDuration)

[Разделить аудиоканалы](https://docs.comfy.org/ru/built-in-nodes/SplitAudioChannels)[SVD_img2vid_Кондиционирование](https://docs.comfy.org/ru/built-in-nodes/SVD_img2vid_Conditioning)
