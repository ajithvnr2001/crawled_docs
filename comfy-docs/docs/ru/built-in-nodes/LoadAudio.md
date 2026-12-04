---
url: https://docs.comfy.org/ru/built-in-nodes/LoadAudio/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.239825+00:00
---

# Загрузить аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadAudio/

аудио

# Загрузить аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LoadAudio загружает аудиофайлы из входной директории и преобразует их в формат, который может быть обработан другими аудиоузлами в ComfyUI.

Копировать страницуКопировать страницу

Узел LoadAudio загружает аудиофайлы из входной директории и преобразует их в формат, который может быть обработан другими аудиоузлами в ComfyUI. Он считывает аудиофайлы и извлекает как данные формы волны, так и частоту дискретизации, делая их доступными для последующих задач обработки аудио.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио`| Аудиофайл для загрузки из входной директории| AUDIO| Да| Все поддерживаемые аудио- и видеофайлы во входной директории  
  
**Примечание:** Узел принимает только аудио- и видеофайлы, находящиеся во входной директории ComfyUI. Файл должен существовать и быть доступным для успешной загрузки.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Аудиоданные, содержащие информацию о форме волны и частоте дискретизации| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `a7fe63cbbb3a854359189e8685936a2b8b855e22c3c282fc77affacf640af010`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadAudio)

[Объединить аудиоканалы](https://docs.comfy.org/ru/built-in-nodes/JoinAudioChannels)[Предварительное прослушивание аудио](https://docs.comfy.org/ru/built-in-nodes/PreviewAudio)
