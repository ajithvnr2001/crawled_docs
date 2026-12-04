---
url: https://docs.comfy.org/ru/built-in-nodes/FluxKontextProImageNode/
title: Flux.1 Kontext [pro] \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.172197+00:00
---

# Flux.1 Kontext [pro] Изображение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxKontextProImageNode/

Image

# Flux.1 Kontext [pro] Изображение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Генерирует или редактирует изображение с помощью Flux.1 Kontext [pro] через BFL API на основе промпта и соотношения сторон.

Копировать страницуКопировать страницу

Генерирует или редактирует изображение с помощью Flux.1 Kontext [pro] через BFL API на основе промпта и соотношения сторон. Если подключён `input_image`, промпт описывает редактирование; без него узел генерирует новое изображение только по промпту.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Промпт для генерации изображения. При наличии входного изображения укажите, что и как редактировать.| STRING| Да| -  
`соотношение_сторон`| Соотношение сторон изображения; должно быть в диапазоне от 1:4 до 4:1 (по умолчанию: `"16:9"`).| STRING| Да| -  
`guidance`| Сила управляющего воздействия для процесса генерации изображения (по умолчанию: 3.0).| FLOAT| Да| от 0.1 до 99.0 (шаг 0.1)  
`steps`| Количество шагов для процесса генерации изображения (по умолчанию: 50).| INT| Да| от 1 до 150  
`seed`| Случайное зерно, используемое для создания шума (по умолчанию: 1234).| INT| Да| от 0 до 18446744073709551615  
`prompt_upsampling`| Выполнять ли апсемплинг промпта. Если включено, промпт автоматически изменяется для более креативной генерации, но результаты недетерминированы, поэтому один и тот же seed не даст в точности одинаковый результат (по умолчанию: `False`). Это расширенная настройка.| BOOLEAN| Да| True / False  
`input_image`| Необязательное изображение для редактирования. Если не указано, промпт проверяется на непустоту.| IMAGE| Нет| -  
  
**Примечание:** Узел отправляет запрос в BFL и выполняет опрос до готовности изображения. Запросы, отклонённые модерацией контента BFL, завершаются ошибкой вместо возврата изображения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированное или отредактированное изображение.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxKontextProImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7a5be7e7859b1aca5130552345c76045ab64be3b4bee588091d147480a9ae1ac`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxKontextProImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxKontextProImageNode)

[Flux.1 Kontext [max] Изображение](https://docs.comfy.org/ru/built-in-nodes/FluxKontextMaxImageNode)[Ideogram Vector Generate SVG](https://docs.comfy.org/ru/built-in-nodes/IdeogramVectorGenerateApi)
