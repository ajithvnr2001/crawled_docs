---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode/
title: Comfy Cloud MiniMax H3: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e [\u0411\u0415\u0422\u0410] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.572030+00:00
---

# Comfy Cloud MiniMax H3: изображение в видео [БЕТА] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode/

расширенный

# Comfy Cloud MiniMax H3: изображение в видео [БЕТА] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Запускает воркфлоу преобразования изображения в видео MiniMax H3 на Comfy Cloud GPU и возвращает видео с соответствующим звуковым сопровождением.

Копировать страницуКопировать страницу

Запускает воркфлоу преобразования изображения в видео MiniMax H3 на Comfy Cloud GPU и возвращает видео с соответствующим звуковым сопровождением. Исходное изображение становится первым кадром. Если подать последний кадр клипа обратно на вход, последовательность продолжится, поэтому последовательное выполнение нескольких запусков позволяет создать более длинный фрагмент видео. Это бета-узел, тарифицируемый по секундам использования GPU.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`первый кадр`| Изображение, с которого начинается видео. Перед запуском воркфлоу оно загружается с размером до 2048x2048 пикселей.| IMAGE| Да| -  
`запрос`| Текстовое описание движения и звуков, которые должны присутствовать в видеофрагменте. Начальные и конечные пробельные символы удаляются перед отправкой.| STRING| Да| от 1 до 4096 символов  
`сид`| Случайное зерно, управляющее сгенерированным результатом (по умолчанию: 42).| INT| Да| от 0 до 18446744073709551615  
`соотношение сторон`| Соотношение сторон сгенерированного видео (по умолчанию: `"1:1"`).| COMBO| Да| `"1:1"`  
`"3:4"`  
`"2:3"`  
`"3:2"`  
`"4:3"`  
`"16:9"`  
`"9:16"`  
`"21:9"`  
`разрешение`| Бюджет размера кадра (по умолчанию: `"480p"`). 720p требует примерно вдвое больше GPU-секунд, чем 480p.| COMBO| Да| `"480p"`  
`"720p"`  
`длительность в секундах`| Длительность в секундах (по умолчанию: 5). Пайплайн квантует длительность шагами по 17 кадров при 24 кадрах/с, поэтому длительность клипа оказывается в пределах примерно двух третей секунды от этого значения.| INT| Да| от 5 до 15  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированное видео со звуковым сопровождением.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMiniMaxH3ImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d3657e266f2b9f789414a106ef66b6c64ec314d27c3b6a99c3a6a9b8584abf61`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode)

[Comfy Cloud MiniMax H3 Первый-последний кадр в видео [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode)[Comfy Cloud MiniMax H3: текст в видео [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode)
