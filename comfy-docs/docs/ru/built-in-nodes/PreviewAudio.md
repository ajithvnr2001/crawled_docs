---
url: https://docs.comfy.org/ru/built-in-nodes/PreviewAudio/
title: \u041f\u0440\u0435\u0434\u0432\u0430\u0440\u0438\u0442\u0435\u043b\u044c\u043d\u043e\u0435 \u043f\u0440\u043e\u0441\u043b\u0443\u0448\u0438\u0432\u0430\u043d\u0438\u0435 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.761118+00:00
---

# Предварительное прослушивание аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PreviewAudio/

аудио

# Предварительное прослушивание аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Preview Audio позволяет прослушивать аудио прямо внутри ComfyUI, не сохраняя его в выходной каталог.

Копировать страницуКопировать страницу

Узел Preview Audio позволяет прослушивать аудио прямо внутри ComfyUI, не сохраняя его в выходной каталог. Он получает аудиовход, проверяет, что аудиоданные действительно присутствуют, а затем воспроизводит их через плеер предпросмотра в интерфейсе, передавая те же аудиоданные дальше в качестве своего выхода.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Аудиоданные для предпросмотра. Если этот вход равен None, узел вызывает ValueError; это может произойти, когда в исходном видео нет аудиодорожки.| AUDIO| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Аудиоданные, переданные без изменений со входа, чтобы узел можно было разместить в середине рабочего процесса.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PreviewAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `02dbc5cb7d6924aae63c59e926a8ea265eb0889dbc2e6b47ff60f666a55d1adf`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PreviewAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PreviewAudio)

[Загрузить аудио](https://docs.comfy.org/ru/built-in-nodes/LoadAudio)[Запись аудио](https://docs.comfy.org/ru/built-in-nodes/RecordAudio)
