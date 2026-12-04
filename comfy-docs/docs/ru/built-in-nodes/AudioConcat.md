---
url: https://docs.comfy.org/ru/built-in-nodes/AudioConcat/
title: \u0410\u0443\u0434\u0438\u043e - \u041a\u043e\u043d\u043a\u0430\u0442\u0435\u043d\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:05.774065+00:00
---

# Аудио - Конкатенация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/AudioConcat/

аудио

# Аудио - Конкатенация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел AudioConcat объединяет два аудиовхода, соединяя их вместе.

Копировать страницуКопировать страницу

Узел AudioConcat объединяет два аудиовхода, соединяя их вместе. Он принимает два аудиовхода и соединяет их в указанном вами порядке, размещая второй аудиофайл либо после, либо перед первым. Узел автоматически обрабатывает различные аудиоформаты, преобразуя моно-аудио в стерео и согласовывая частоты дискретизации между двумя входами.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio1`| Первый аудиовход для объединения| AUDIO| Да| -  
`audio2`| Второй аудиовход для объединения| AUDIO| Да| -  
`направление`| Определяет, добавлять audio2 после или перед audio1 (по умолчанию: “after”)| COMBO| Да| `"after"`  
`"before"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Объединённое аудио, содержащее оба входных аудиофайла, соединённые вместе| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/AudioConcat/ru.md)

* * *

**Source fingerprint (SHA-256):** `b54046e29761cf27bc5b1c065dac87846613afc0b5cbb296632628bf7d4527b7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/AudioConcat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/AudioConcat)

[Аудио - Настроить громкость](https://docs.comfy.org/ru/built-in-nodes/AudioAdjustVolume)[Эквалайзер (3-полосный)](https://docs.comfy.org/ru/built-in-nodes/AudioEqualizer3Band)
