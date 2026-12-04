---
url: https://docs.comfy.org/ru/built-in-nodes/AudioEncoderEncode/
title: \u0410\u0443\u0434\u0438\u043e\u044d\u043d\u043a\u043e\u0434\u0435\u0440 - \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.561647+00:00
---

# Аудиоэнкодер - Кодирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AudioEncoderEncode/

Conditioning

# Аудиоэнкодер - Кодирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AudioEncoderEncode преобразует аудио в закодированное представление с помощью модели аудиокодера.

Копировать страницуКопировать страницу

Узел AudioEncoderEncode преобразует аудио в закодированное представление с помощью модели аудиокодера. Он принимает аудиокодер и аудиовход, затем извлекает форму сигнала и частоту дискретизации из аудио и передаёт их кодеру для создания закодированного вывода.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`аудио_энкодер`| Модель аудиокодера, используемая для обработки аудиовхода| AUDIO_ENCODER| Да| -  
`аудио`| Аудиоданные, содержащие информацию о форме сигнала и частоте дискретизации| AUDIO| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Закодированное аудиопредставление, созданное аудиокодером| AUDIO_ENCODER_OUTPUT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioEncoderEncode/ru.md)

* * *

**Source fingerprint (SHA-256):** `85f77152ccc1e3f4687e2b655283e69e03d90b862d6a676dcb89ea973dd70a63`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AudioEncoderEncode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AudioEncoderEncode)

[TextEncodeZImageOmni](https://docs.comfy.org/ru/built-in-nodes/TextEncodeZImageOmni)[Установить последний слой CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPSetLastLayer)
