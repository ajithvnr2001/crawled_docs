---
url: https://docs.comfy.org/ru/built-in-nodes/GrokImageEditNode/
title: Grok Image Edit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.625064+00:00
---

# Grok Image Edit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GrokImageEditNode/

Grok

# Grok Image Edit - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Grok Image Edit изменяет существующее изображение на основе текстового запроса.

Копировать страницуКопировать страницу

Узел Grok Image Edit изменяет существующее изображение на основе текстового запроса. Он отправляет входное изображение (изображения) и ваше описание в Grok API и возвращает одно или несколько новых сгенерированных изображений, соответствующих запросу. Этот узел помечен как устаревший.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Конкретная модель ИИ для редактирования изображений.| COMBO| Да| `"grok-imagine-image-quality"`  
`"grok-imagine-image-pro"`  
`"grok-imagine-image"`  
`image`| Входное изображение (изображения) для редактирования.| IMAGE| Да|   
`prompt`| Текстовый запрос, используемый для генерации изображения. Многострочный текст; должен содержать хотя бы один непробельный символ.| STRING| Да|   
`resolution`| Разрешение выходного изображения.| COMBO| Да| `"1K"`  
`"2K"`  
`number_of_images`| Количество отредактированных изображений для генерации (по умолчанию: 1).| INT| Да| от 1 до 10  
`seed`| Сид для определения, должен ли узел перезапуститься; фактические результаты недетерминированы независимо от сида (по умолчанию: 0).| INT| Да| от 0 до 2147483647  
`соотношение сторон`| Соотношение сторон выходного изображения. Допускается только когда к входу `image` подключено несколько изображений (по умолчанию: “auto”).| COMBO| Нет| `"auto"`  
`"1:1"`  
`"2:3"`  
`"3:2"`  
`"3:4"`  
`"4:3"`  
`"9:16"`  
`"16:9"`  
`"9:19.5"`  
`"19.5:9"`  
`"9:20"`  
`"20:9"`  
`"1:2"`  
`"2:1"`  
  
**Примечание:** `grok-imagine-image-quality` и `grok-imagine-image-pro` больше не поддерживаются xAI и теперь работают как `grok-imagine-image-2.0` с низким качеством. **Важные ограничения:**

  * Вход `image` поддерживает до 3 изображений, за исключением использования модели `grok-imagine-image-pro`, которая поддерживает только 1 входное изображение.
  * Параметр `aspect_ratio` можно установить в пользовательское значение (не “auto”) только когда к входу `image` подключено несколько изображений. Установка пользовательского соотношения сторон с одним входным изображением приведёт к ошибке.
  * Параметр `prompt` должен содержать хотя бы один непробельный символ.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Отредактированные изображения, сгенерированные узлом. Если сгенерировано более одного изображения, изображения объединяются в один пакет.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GrokImageEditNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `8328824c1936120581305d11641d60cc44f4eb548f64ce5a6f325a6fbcfd2747`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GrokImageEditNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GrokImageEditNode)

[Nano Banana 2.1](https://docs.comfy.org/ru/built-in-nodes/GeminiNanoBanana2V2)[Grok Image Edit](https://docs.comfy.org/ru/built-in-nodes/GrokImageEditNodeV2)
