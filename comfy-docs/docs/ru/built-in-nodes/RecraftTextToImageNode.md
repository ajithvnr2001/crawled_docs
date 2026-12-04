---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftTextToImageNode/
title: Recraft: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.759871+00:00
---

# Recraft: текст в изображение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftTextToImageNode/

Recraft

# Recraft: текст в изображение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Generates images synchronously based on prompt and resolution.

Копировать страницуКопировать страницу

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Запрос для генерации изображения. (по умолчанию: "")| STRING| Да| -  
`size`| Размер генерируемого изображения. (по умолчанию: “1024x1024”)| COMBO| Да| ”1024x1024"  
"1152x896"  
"896x1152"  
"1216x832"  
"832x1216"  
"1344x768"  
"768x1344"  
"1536x640"  
"640x1536”  
`n`| Количество изображений для генерации. (по умолчанию: 1)| INT| Да| 1-6  
`seed`| Сид, определяющий, должен ли узел выполняться заново; фактические результаты недетерминированы независимо от сида. (по умолчанию: 0)| INT| Да| 0-18446744073709551615  
`recraft_style`| Необязательный выбор стиля для генерации изображения. Если не указан, по умолчанию используется стиль “realistic_image”.| RECRAFT_STYLE| Нет| Доступно несколько вариантов  
`negative_prompt`| Необязательное текстовое описание нежелательных элементов на изображении. (по умолчанию: "")| STRING| Нет| -  
`recraft_controls`| Необязательные дополнительные параметры управления генерацией через узел Recraft Controls.| RECRAFT_CONTROLS| Нет| Доступно несколько вариантов  
  
**Примечание:** Параметр `seed` управляет только тем, когда узел выполняется заново, но не делает генерацию изображений детерминированной. Фактические выходные изображения будут различаться даже при одинаковом значении seed. **Примечание:** Параметр `prompt` должен содержать от 1 до 1000 символов. **Примечание:** Если вы используете `style_id` из Infinite Style Library, убедитесь, что это не стиль Vector art, так как в этом случае вместо изображения будут возвращены SVG-данные, что приведёт к ошибке. **Примечание:** Это платный API-узел. Стоимость составляет $0.0572 за одно сгенерированное изображение, исходя из значения `n`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированное изображение(я) в виде пакетного тензора. Если генерируется несколько изображений (n > 1), они объединяются по размерности пакета.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftTextToImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d0955cb57c93c752b19379b4c4f9c85dc72cdf6309bc433024f115fa7b996f4d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftTextToImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftTextToImageNode)

[Recraft Style - Реалистичное изображение](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3RealisticImage)[Recraft: Текст в вектор](https://docs.comfy.org/ru/built-in-nodes/RecraftTextToVectorNode)
