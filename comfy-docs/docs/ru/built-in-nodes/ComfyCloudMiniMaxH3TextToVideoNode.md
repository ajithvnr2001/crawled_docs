---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode/
title: Comfy Cloud MiniMax H3: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e [\u0411\u0415\u0422\u0410] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.184951+00:00
---

# Comfy Cloud MiniMax H3: текст в видео [БЕТА] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode/

расширенный

# Comfy Cloud MiniMax H3: текст в видео [БЕТА] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Запускает рабочий процесс преобразования текста в видео MiniMax H3 на GPU Comfy Cloud и возвращает видео с соответствующей звуковой дорожкой.

Копировать страницуКопировать страницу

Запускает рабочий процесс преобразования текста в видео MiniMax H3 на GPU Comfy Cloud и возвращает видео с соответствующей звуковой дорожкой. Видео и звук создаются за один проход, а не накладываются позднее. Это бета-узел, тарификация ведётся по секундам GPU.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`запрос`| Текстовое описание видео, включая звуки, которые должны сопровождать сцену. Пробельные символы в начале и конце удаляются перед отправкой.| STRING| Да| от 1 до 4096 символов  
`сид`| Случайное зерно, управляющее сгенерированным результатом (по умолчанию: 42).| INT| Да| от 0 до 18446744073709551615  
`соотношение сторон`| Соотношение сторон сгенерированного видео (по умолчанию: `"16:9"`).| COMBO| Да| `"1:1"`  
`"3:4"`  
`"2:3"`  
`"3:2"`  
`"4:3"`  
`"16:9"`  
`"9:16"`  
`"21:9"`  
`разрешение`| Ограничение размера кадра (по умолчанию: `"480p"`). 720p требует примерно вдвое больше GPU-секунд, чем 480p.| COMBO| Да| `"480p"`  
`"720p"`  
`длительность в секундах`| Длительность в секундах (по умолчанию: 5). Конвейер разбивает длительность на шаги по 17 кадров при 24 кадрах/с, поэтому фактическая длительность клипа будет отличаться от указанного значения не более чем примерно на две трети секунды.| INT| Да| от 5 до 15  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированное видео со звуковой дорожкой.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMiniMaxH3TextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `bd1cbc80baa3b77ba48b529119495052252570b949676742b4c77cfe86b70ee2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode)

[Comfy Cloud MiniMax H3: изображение в видео [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode)[Comfy Cloud MiniMax Music 3: текст в аудио [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode)
