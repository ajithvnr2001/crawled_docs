---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftReplaceBackgroundNode/
title: Recraft \u0417\u0430\u043c\u0435\u043d\u0430 \u0424\u043e\u043d\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.325071+00:00
---

# Recraft Замена Фона - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftReplaceBackgroundNode/

Recraft

# Recraft Замена Фона - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Заменяет фон на изображении на основе предоставленного промпта.

Копировать страницуКопировать страницу

Заменяет фон на изображении на основе предоставленного промпта. Этот узел использует API Recraft для генерации новых фонов для ваших изображений в соответствии с вашим текстовым описанием, позволяя полностью преобразовать фон, сохранив основной объект нетронутым. Каждое изображение во входном пакете обрабатывается отдельно, а результаты объединяются в один выходной пакет.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для обработки| IMAGE| Да| -  
`промпт`| Промпт для генерации изображения (по умолчанию: пусто)| STRING| Да| -  
`n`| Количество изображений для генерации (по умолчанию: 1)| INT| Да| 1-6  
`seed`| Параметр, определяющий, должен ли узел выполняться повторно; фактические результаты недетерминированы независимо от seed (по умолчанию: 0)| INT| Да| 0-18446744073709551615  
`recraft_style`| Необязательный выбор стиля для генерируемого фона. Если не указан, по умолчанию используется стиль “realistic_image”| STYLEV3| Нет| -  
`негативный_промпт`| Необязательное текстовое описание нежелательных элементов на изображении (по умолчанию: пусто)| STRING| Нет| -  
  
**Примечания:**

  * Параметр `seed` управляет тем, когда узел выполняется повторно, но не гарантирует детерминированные результаты из-за особенностей внешнего API.
  * Если `recraft_style` не подключён или оставлен пустым, узел использует стиль `realistic_image`.
  * Если `negative_prompt` оставлен пустым, он не отправляется с запросом.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированные изображения с заменённым фоном. Для каждого входного изображения количество сгенерированных результатов определяется параметром `n`.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftReplaceBackgroundNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `45a2607ae73cc67caa98d33bf536feda83a2021d960dec7cca76cbe0b9fc47ef`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftReplaceBackgroundNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftReplaceBackgroundNode)

[Recraft Remove Background](https://docs.comfy.org/ru/built-in-nodes/RecraftRemoveBackgroundNode)[Recraft Стиль - Цифровая иллюстрация](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3DigitalIllustration)
