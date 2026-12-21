---
url: https://docs.comfy.org/ru/built-in-nodes/Kling45DraftToFinalNode/
title: Kling 4.5: \u0438\u0437 \u0447\u0435\u0440\u043d\u043e\u0432\u0438\u043a\u0430 \u0432 \u0444\u0438\u043d\u0430\u043b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.995531+00:00
---

# Kling 4.5: из черновика в финал - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Kling45DraftToFinalNode/

Video

# Kling 4.5: из черновика в финал - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Рендерит черновик Kling 4.5 480p как то же видео в 1080p, с теми же планами, движением и аудио.

Копировать страницуКопировать страницу

Рендерит черновик Kling 4.5 480p как то же видео в 1080p, с теми же планами, движением и аудио. Укажите выход `draft_id` от запуска Kling 4.5 Text to Video или Image to Video в 480p либо вставьте ID черновика. Каждый запуск оплачивается повторно по тарифу 1080p за длительность черновика.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Выбор модели. `"kling-4.5-preview"` финализирует черновики в 1080p. При выборе модели ниже отображаются её входы.| DYNAMIC_COMBO| Да| `"kling-4.5-preview"`  
  
### Входы kling-4.5-preview

Эти входы появляются, когда `model` установлен в `"kling-4.5-preview"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`draft_id`| Выход `draft_id` от запуска Kling 4.5 Text to Video или Image to Video в 480p либо вставленный ID черновика. Перед созданием черновика установите управление seed в соответствующем узле Text to Video или Image to Video в фиксированное значение; изменение этого управления после не восстанавливает проверенный seed, поэтому следующий запуск создаст новый черновик вместо повторного использования проверенного. Финализировать можно только черновик, созданный этим аккаунтом за последние 14 дней. По умолчанию: пустая строка.| STRING| Да| -  
`resolution`| Разрешение итогового отрендеренного видео. Kling 4.5 Draft to Final рендерит только 1080p.| COMBO| Да| `"1080p"`  
  
**Ограничения и поведение:**

  * `draft_id` должен быть непустой строкой.
  * Финализировать можно только черновик, созданный текущим аккаунтом за последние 14 дней.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированное видео, загруженное от провайдера после завершения задачи.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Kling45DraftToFinalNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `3b717e33919589b86b6da0ce1d31e932a4bca1b87c6b5c161ad786dcbac594e2`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Kling45DraftToFinalNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Kling45DraftToFinalNode)

[HappyWan: расширение видео](https://docs.comfy.org/ru/built-in-nodes/HappyWanVideoExtendApi)[Kling 4.5: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/Kling45ImageToVideoNode)
