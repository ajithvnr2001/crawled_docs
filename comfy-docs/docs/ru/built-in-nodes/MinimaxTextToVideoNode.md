---
url: https://docs.comfy.org/ru/built-in-nodes/MinimaxTextToVideoNode/
title: MiniMax: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:43.581414+00:00
---

# MiniMax: текст в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MinimaxTextToVideoNode/

Minimax

# MiniMax: текст в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Эта документация была создана с помощью ИИ.

Копировать страницуКопировать страницу

Эта документация была создана с помощью ИИ. Если вы нашли ошибки или у вас есть предложения по улучшению, пожалуйста, не стесняйтесь вносить свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxTextToVideoNode/en.md) Синхронно генерирует видео на основе текстового запроса и дополнительных параметров с помощью API MiniMax. Этот узел создает видеоконтент из текстовых описаний, подключаясь к сервису преобразования текста в видео MiniMax.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt_text`| Текстовый запрос для управления генерацией видео| STRING| Да| -  
`model`| Модель для генерации видео (по умолчанию: “T2V-01”)| COMBO| Нет| ”T2V-01"  
"T2V-01-Director”  
`seed`| Случайное зерно, используемое для создания шума (по умолчанию: 0)| INT| Нет| от 0 до 18446744073709551615  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео на основе входного запроса| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxTextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `bdbd8f9defc4c626f07b36c1ba9859155fa90a2d7ef9a491c30dac4d003d39be`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MinimaxTextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MinimaxTextToVideoNode)

[MiniMax: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/MinimaxImageToVideoNode)[PixVerse: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/PixverseImageToVideoNode)
