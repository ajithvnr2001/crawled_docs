---
url: https://docs.comfy.org/ru/built-in-nodes/RecordAudio/
title: \u0417\u0430\u043f\u0438\u0441\u044c \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:52.151928+00:00
---

# Запись аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecordAudio/

аудио

# Запись аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел RecordAudio загружает аудиофайлы, которые были записаны или выбраны через интерфейс записи звука.

Копировать страницуКопировать страницу

Узел RecordAudio загружает аудиофайлы, которые были записаны или выбраны через интерфейс записи звука. Он обрабатывает аудиофайл и преобразует его в формат сигнала (waveform), который может использоваться другими узлами обработки звука в рабочем процессе. Узел автоматически определяет частоту дискретизации и подготавливает аудиоданные для дальнейшей обработки.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Входная аудиозапись из интерфейса записи звука| AUDIO_RECORD| Да| Н/Д  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Обработанные аудиоданные, содержащие информацию о сигнале и частоте дискретизации| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecordAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `3648f3c71f60f69e9ca117e25e9706187470866a1869ba9b8e5feceb42a7493a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecordAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecordAudio)

[Предварительное прослушивание аудио](https://docs.comfy.org/ru/built-in-nodes/PreviewAudio)[Сохранить аудио](https://docs.comfy.org/ru/built-in-nodes/SaveAudio)
