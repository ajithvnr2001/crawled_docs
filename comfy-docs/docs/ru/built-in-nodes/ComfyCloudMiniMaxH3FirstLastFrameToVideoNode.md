---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode/
title: Comfy Cloud MiniMax H3 \u041f\u0435\u0440\u0432\u044b\u0439-\u043f\u043e\u0441\u043b\u0435\u0434\u043d\u0438\u0439 \u043a\u0430\u0434\u0440 \u0432 \u0432\u0438\u0434\u0435\u043e [\u0411\u0415\u0422\u0410] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.495844+00:00
---

# Comfy Cloud MiniMax H3 Первый-последний кадр в видео [БЕТА] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode/

расширенный

# Comfy Cloud MiniMax H3 Первый-последний кадр в видео [БЕТА] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Запускает рабочий процесс MiniMax H3 для первого и последнего кадров на GPU Comfy Cloud и возвращает движение между двумя ключевыми кадрами с соответствующей

Копировать страницуКопировать страницу

Запускает рабочий процесс MiniMax H3 для первого и последнего кадров на GPU Comfy Cloud и возвращает движение между двумя ключевыми кадрами с соответствующей звуковой дорожкой. Укажите начальный и конечный кадры, и модель заполнит фрагмент между ними. Последний кадр необязателен: если его не указывать, движение будет развиваться от первого кадра. Это бета-узел, тарифицируется по секундам GPU.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`first_frame`| Изображение, с которого начинается видео. Перед запуском рабочего процесса оно загружается с размером до 2048x2048 пикселей.| IMAGE| Да| -  
`последний кадр`| Необязательный конечный кадр. Если он подключён, сгенерированное движение заканчивается на этом изображении; без него движение будет развиваться от `first_frame`.| IMAGE| Нет| -  
`prompt`| Текстовое описание движения и звуков, которые должны присутствовать во фрагменте. Пробелы в начале и конце удаляются перед отправкой.| STRING| Да| От 1 до 4096 символов  
`seed`| Случайное зерно, управляющее сгенерированным результатом (по умолчанию: 42).| INT| Да| От 0 до 18446744073709551615  
`aspect_ratio`| Соотношение сторон сгенерированного видео (по умолчанию: `"1:1"`).| COMBO| Да| `"1:1"`  
`"3:4"`  
`"2:3"`  
`"3:2"`  
`"4:3"`  
`"16:9"`  
`"9:16"`  
`"21:9"`  
`resolution`| Бюджет размера кадра (по умолчанию: `"480p"`). 720p стоит примерно вдвое больше GPU-секунд, чем 480p.| COMBO| Да| `"480p"`  
`"720p"`  
`duration_seconds`| Длительность в секундах (по умолчанию: 5). Пайплайн квантует значение шагами по 17 кадров при 24 fps, поэтому итоговый клип отклоняется от указанного значения не более чем примерно на две трети секунды.| INT| Да| От 5 до 15  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированное видео со звуковой дорожкой.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `5b9d1a2155951fb953e94726f0c6ca7720a805ab5d3015adaa5cc496acaa0de3`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyCloudMiniMaxH3FirstLastFrameToVideoNode)

[SeedVR2ProgressiveSampler](https://docs.comfy.org/ru/built-in-nodes/SeedVR2ProgressiveSampler)[Comfy Cloud MiniMax H3: изображение в видео [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMiniMaxH3ImageToVideoNode)
