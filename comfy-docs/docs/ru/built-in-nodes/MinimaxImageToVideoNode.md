---
url: https://docs.comfy.org/ru/built-in-nodes/MinimaxImageToVideoNode/
title: MiniMax: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:43.314751+00:00
---

# MiniMax: изображение в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MinimaxImageToVideoNode/

Minimax

# MiniMax: изображение в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует видео синхронно на основе изображения, текстовой подсказки и дополнительных параметров с использованием API MiniMax.

Копировать страницуКопировать страницу

Генерирует видео синхронно на основе изображения, текстовой подсказки и дополнительных параметров с использованием API MiniMax. Этот узел принимает входное изображение и текстовое описание для создания видеопоследовательности с различными доступными опциями модели и настройками конфигурации.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Изображение, используемое в качестве первого кадра для генерации видео| IMAGE| Да| -  
`текстовый промпт`| Текстовая подсказка для управления генерацией видео (по умолчанию: пустая строка)| STRING| Да| -  
`модель`| Модель, используемая для генерации видео (по умолчанию: “I2V-01”)| COMBO| Да| ”I2V-01-Director"  
"I2V-01"  
"I2V-01-live”  
`seed`| Случайное зерно, используемое для создания шума (по умолчанию: 0)| INT| Нет| от 0 до 18446744073709551615  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеовыход| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `9ad1659352e363361f09d6a7a0e24835056b20cc84532247251f516b0ac284e8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MinimaxImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MinimaxImageToVideoNode)

[MiniMax Hailuo Видео](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuoVideoNode)[MiniMax: текст в видео](https://docs.comfy.org/ru/built-in-nodes/MinimaxTextToVideoNode)
