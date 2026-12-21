---
url: https://docs.comfy.org/ru/built-in-nodes/Kling45TextToVideoNode/
title: Kling 4.5: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:31.156902+00:00
---

# Kling 4.5: текст в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Kling45TextToVideoNode/

Video

# Kling 4.5: текст в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует видео со звуком по текстовому запросу с помощью модели Kling 4.5.

Копировать страницуКопировать страницу

Генерирует видео со звуком по текстовому запросу с помощью модели Kling 4.5. При 480p результат является черновиком: подключите выход `draft_id` узла к Kling 4.5 Draft to Final, чтобы отрендерить то же видео в 1080p.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Селектор модели. `"kling-4.5-preview"` рендерит черновики 480p или финальные видео 1080p длительностью от 3 до 45 секунд. При выборе модели ниже отображаются её входы.| DYNAMIC_COMBO| Да| `"kling-4.5-preview"`  
  
### Входы kling-4.5-preview

Эти входы появляются, когда для `model` задано значение `"kling-4.5-preview"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовое описание видео для генерации. Должно содержать хотя бы один символ.| STRING| Да| Многострочный текст  
`resolution`| Разрешение выходного видео. Результат 480p является черновиком: Kling 4.5 Draft to Final превращает его в то же видео в 1080p. По умолчанию: `"480p"`.| COMBO| Да| `"480p"`  
`"1080p"`  
`aspect_ratio`| Соотношение сторон выходного видео. По умолчанию: `"16:9"`.| COMBO| Да| `"16:9"`  
`"9:16"`  
`"1:1"`  
`"21:9"`  
`"4:3"`  
`"3:4"`  
`duration`| Длительность генерируемого видео в секундах. По умолчанию: 5.| INT| Да| от 3 до 45  
`seed`| Сид определяет, должен ли узел выполняться повторно; результаты недетерминированы независимо от значения сида. По умолчанию: 42.| INT| Да| от 0 до 2147483647  
  
**Ограничения и поведение:**

  * Только результаты 480p являются черновиками. Если для `resolution` задано `"1080p"`, отключите выход `draft_id`; подключённый `draft_id` вызывает ошибку.
  * Выход `draft_id` идентифицирует задачу, чтобы результат 480p можно было позже отрендерить в 1080p с помощью Kling 4.5 Draft to Final.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированное видео, скачиваемое от провайдера после завершения задачи.| VIDEO  
`draft_id`| Kling ID результата 480p. Подключите его к Kling 4.5 Draft to Final, чтобы отрендерить финальное видео 1080p.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Kling45TextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `564dac82fd84aba9fc4716c8d0eb0e1256e5cd7947e644ee12e18c18731045f6`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Kling45TextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Kling45TextToVideoNode)

[Kling 4.5: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/Kling45ImageToVideoNode)[LtxApiVideoLayoutToRender](https://docs.comfy.org/ru/built-in-nodes/LtxApiVideoLayoutToRender)
