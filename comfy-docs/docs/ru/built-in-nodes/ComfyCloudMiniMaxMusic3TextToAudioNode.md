---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode/
title: Comfy Cloud MiniMax Music 3: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0430\u0443\u0434\u0438\u043e [\u0411\u0415\u0422\u0410] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.720547+00:00
---

# Comfy Cloud MiniMax Music 3: текст в аудио [БЕТА] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode/

расширенный

# Comfy Cloud MiniMax Music 3: текст в аудио [БЕТА] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Запускает рабочий процесс MiniMax Music 3 на GPU Comfy Cloud и возвращает сгенерированную песню.

Копировать страницуКопировать страницу

Запускает рабочий процесс MiniMax Music 3 на GPU Comfy Cloud и возвращает сгенерированную песню. Промпт задаёт стиль, инструментальную аранжировку и настроение; текст исполняется вокально, а не описывается, а пустой текст оставляет трек инструментальным. Это бета-узел, оплата производится по секундам работы GPU.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Описание песни: стиль, инструментальная аранжировка и настроение. Начальные и конечные пробелы удаляются перед отправкой.| STRING| Да| от 1 до 4096 символов  
`текст песни`| Слова для исполнения. Оставьте пустым для инструментальной композиции.| STRING| Нет| от 0 до 4096 символов  
`сид`| Случайное зерно (seed), которое управляет сгенерированным результатом (по умолчанию: 42).| INT| Да| от 0 до 9223372036854775807  
`максимальная длительность`| Максимальная длительность трека в секундах (по умолчанию: 120.0). Модель может завершить песню раньше.| FLOAT| Да| от 0.04 до 360.0 (шаг 0.04)  
`качество аудио`| Битрейт выходного аудио. `"V0"` — переменный битрейт и наивысшее качество из трёх (по умолчанию: `"V0"`).| COMBO| Да| `"V0"`  
`"128k"`  
`"320k"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`AUDIO`| Сгенерированная песня.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMiniMaxMusic3TextToAudioNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `defc8d97071f2eaef4b00c6df721f4d10756e4867fefa22c1db7b8c3aafb6b7b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode)

[Comfy Cloud MiniMax H3: текст в видео [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode)[Аудио - Настроить громкость](https://docs.comfy.org/ru/built-in-nodes/AudioAdjustVolume)
