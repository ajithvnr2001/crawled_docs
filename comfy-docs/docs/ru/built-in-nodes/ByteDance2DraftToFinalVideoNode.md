---
url: https://docs.comfy.org/ru/built-in-nodes/ByteDance2DraftToFinalVideoNode/
title: ByteDance Seedance 2.5: \u0438\u0437 \u0447\u0435\u0440\u043d\u043e\u0432\u0438\u043a\u0430 \u0432 \u0444\u0438\u043d\u0430\u043b\u044c\u043d\u043e\u0435 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:39.410139+00:00
---

# ByteDance Seedance 2.5: из черновика в финальное видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ByteDance2DraftToFinalVideoNode/

Bytedance

# ByteDance Seedance 2.5: из черновика в финальное видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел рендерит финальное видео черновика Seedance 2.5 в разрешении 1080p или 4k.

Копировать страницуКопировать страницу

Этот узел рендерит финальное видео черновика Seedance 2.5 в разрешении 1080p или 4k. Черновик — это быстрое превью в 480p: в узле видео Seedance 2.5 (текст в видео, первый и последний кадр в видео или референс в видео) установите `model` в `Seedance 2.5 Draft`, запустите его и подключите его выход `draft_task_id` сюда. Финальное видео сохраняет сцену и движение черновика и повторно использует промпт, референсы, длительность, соотношение сторон и настройку аудио, которые создали черновик.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`draft_task_id`| Выход `draft_task_id` узла Seedance, запущенного с моделью Seedance 2.5 Draft, или вставленный ID задачи черновика. При повторном запуске узла-производителя установите его управление seed в fixed, иначе следующий запуск создаст новый черновик вместо повторного использования того, который вы просмотрели.| STRING| Да| -  
`водяной знак`| Добавлять ли водяной знак на видео. По умолчанию False. Это расширенная настройка.| BOOLEAN| Нет| True / False  
`разрешение`| Разрешение финального видео. Для 4k используйте точное значение в нижнем регистре `"4k"`. По умолчанию: `"1080p"`.| COMBO| Нет| `"1080p"`  
`"4k"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Отрендеренное финальное видео, скачанное от провайдера после завершения задачи рендеринга.| VIDEO  
  
**Примечание:** Черновик можно отрендерить в течение 7 дней после его создания. ID задачи черновика сам по себе идентифицирует черновик, поэтому промпт, референсы, длительность, соотношение сторон и настройку аудио не нужно передавать повторно.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2DraftToFinalVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `f3e0831f434a186756cf6af18afa92a8b448e4c184fb2695ccce93c690e84abe`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ByteDance2DraftToFinalVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ByteDance2DraftToFinalVideoNode)

[Bria Video Замена Фона](https://docs.comfy.org/ru/built-in-nodes/BriaVideoReplaceBackground)[ByteDance Seedance 2.0: от первого и последнего кадра к видео](https://docs.comfy.org/ru/built-in-nodes/ByteDance2FirstLastFrameNode)
