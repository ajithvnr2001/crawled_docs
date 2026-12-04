---
url: https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3SigmaShift/
title: MiniMax H3 Sigma Shift - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:42.272515+00:00
---

# MiniMax H3 Sigma Shift - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3SigmaShift/

Minimax

# MiniMax H3 Sigma Shift - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Задает значения сдвига видеопотока и аудиопотока для модели MiniMax H3.

Копировать страницуКопировать страницу

Задает значения сдвига видеопотока и аудиопотока для модели MiniMax H3. Сдвиг видео управляет сигма-расписанием сэмплера, а оба значения сдвига передаются во внутренний трансформатор модели, который использует их для вывода аудиорасписания из общей базовой сетки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, к которой применяется патч сдвига сигмы. Узел клонирует модель, поэтому исходная модель остается без изменений.| MODEL| Да| -  
`shift_video`| Значение сдвига видеопотока. Управляет сигма-расписанием сэмплера. По умолчанию: 12.0.| FLOAT| Да| 0.01–100.0  
`shift_audio`| Значение сдвига аудиопотока. Используется моделью для вывода аудиорасписания. По умолчанию: 3.0.| FLOAT| Да| 0.01–100.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Клонированная модель с примененными настройками сдвига сигмы для видео и аудио.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MiniMaxH3SigmaShift/ru.md)

* * *

**Source fingerprint (SHA-256):** `0f731585cc1a9c87a3e54341757c4cf4e490d1d4718ecf458bd2b9f4378af63f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MiniMaxH3SigmaShift.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MiniMaxH3SigmaShift)

[Применить MiniMax H3 Fun ControlNet](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3FunControlNetApply)[QwenImageDiffsynthControlnet](https://docs.comfy.org/ru/built-in-nodes/QwenImageDiffsynthControlnet)
