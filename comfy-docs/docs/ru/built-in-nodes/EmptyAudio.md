---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0439 \u0430\u0443\u0434\u0438\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.181831+00:00
---

# Пустой аудио - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyAudio/

аудио

# Пустой аудио - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EmptyAudio генерирует аудиоклип с тишиной, используя заданные длительность, частоту дискретизации и конфигурацию каналов.

Копировать страницуКопировать страницу

Узел EmptyAudio генерирует аудиоклип с тишиной, используя заданные длительность, частоту дискретизации и конфигурацию каналов. Он создает волновую форму, состоящую из нулевых значений, что обеспечивает полную тишину в течение указанного времени. Этот узел полезен для создания аудиозаполнителей или генерации отрезков тишины в аудиопроцессах.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`длительность`| Длительность пустого аудиоклипа в секундах (по умолчанию: 60.0)| FLOAT| Да| 0.0 до 1.8446744073709552e+19  
`частота_дискретизации`| Частота дискретизации пустого аудиоклипа (по умолчанию: 44100)| INT| Да| 1 до 192000  
`каналы`| Количество аудиоканалов (1 для моно, 2 для стерео) (по умолчанию: 2)| INT| Да| 1 до 2  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Сгенерированный аудиоклип с тишиной, содержащий данные волновой формы и информацию о частоте дискретизации| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `61b9cd6c8e518f28533b7586fdd1f909e5c356c7f2f7690da4e1ec7965d53c5d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyAudio)

[Аудио - Слияние](https://docs.comfy.org/ru/built-in-nodes/AudioMerge)[Объединить аудиоканалы](https://docs.comfy.org/ru/built-in-nodes/JoinAudioChannels)
