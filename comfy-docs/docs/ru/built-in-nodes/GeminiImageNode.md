---
url: https://docs.comfy.org/ru/built-in-nodes/GeminiImageNode/
title: Google Gemini Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:23.631138+00:00
---

# Google Gemini Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GeminiImageNode/

Gemini

# Google Gemini Image - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел GeminiImage генерирует текстовые ответы и изображения с использованием моделей Google Gemini AI.

Копировать страницуКопировать страницу

Узел GeminiImage генерирует текстовые ответы и изображения с использованием моделей Google Gemini AI. Он позволяет подавать мультимодальные входные данные, включая текстовые запросы, изображения и файлы, для создания связных текстовых и графических результатов. Узел обрабатывает всё взаимодействие с API и разбор ответов новейших моделей Gemini.

## Входные параметры

Параметр| Описание| Тип данных| Тип ввода| По умолчанию| Диапазон  
---|---|---|---|---|---  
`prompt`| Текстовый запрос для генерации| STRING| обязательный| ""| -  
`model`| Модель Gemini, используемая для генерации ответов| COMBO| обязательный| gemini_2_5_flash_image_preview| Доступные модели Gemini  
Варианты извлекаются из перечисления GeminiImageModel  
`seed`| Когда seed зафиксирован на определённом значении, модель прилагает максимальные усилия для предоставления одинакового ответа на повторные запросы. Детерминированный вывод не гарантируется. Кроме того, изменение модели или настроек параметров, таких как температура, может вызвать вариации в ответе даже при использовании одного и того же значения seed. По умолчанию используется случайное значение seed| INT| обязательный| 42| от 0 до 18446744073709551615  
`images`| Необязательное изображение(я) для использования в качестве контекста для модели. Чтобы включить несколько изображений, можно использовать узел Batch Images| IMAGE| опциональный| None| -  
`files`| Необязательный файл(ы) для использования в качестве контекста для модели. Принимает входные данные от узла Gemini Generate Content Input Files| GEMINI_INPUT_FILES| опциональный| None| -  
  
_Примечание: Узел включает скрытые параметры (`auth_token`, `comfy_api_key`, `unique_id`), которые автоматически обрабатываются системой и не требуют ввода от пользователя._

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированное изображение в ответе от модели Gemini| IMAGE  
`STRING`| Сгенерированный текстовый ответ от модели Gemini| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GeminiImageNode/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GeminiImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GeminiImageNode)

[Nano Banana Pro (Google Gemini Image)](https://docs.comfy.org/ru/built-in-nodes/GeminiImage2Node)[Nano Banana 2](https://docs.comfy.org/ru/built-in-nodes/GeminiNanoBanana2)
