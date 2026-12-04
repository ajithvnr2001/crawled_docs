---
url: https://docs.comfy.org/ru/built-in-nodes/BriaIncreaseResolution/
title: Bria: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:08.323947+00:00
---

# Bria: увеличение разрешения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaIncreaseResolution/

Bria

# Bria: увеличение разрешения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Bria Increase Resolution масштабирует входное изображение с коэффициентом 2x или 4x, используя сервис увеличения изображений Bria, сохраняя исходное содержимое.

Копировать страницуКопировать страницу

Bria Increase Resolution масштабирует входное изображение с коэффициентом 2x или 4x, используя сервис увеличения изображений Bria, сохраняя исходное содержимое. Узел загружает изображение, отправляет его на обработку в сервис Bria, ожидает результата и возвращает изображение с увеличенным разрешением.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для увеличения разрешения.| IMAGE| Да| Одно изображение  
`desired_increase`| Множитель разрешения. Выходное изображение должно укладываться в 8192 пикселя по каждой стороне.| COMBO| Да| ”2"  
"4”  
`auto_downscale`| Автоматически снижает множитель и уменьшает входное изображение, если этого всё ещё недостаточно, когда выходное изображение превысило бы ограничение. (по умолчанию: False)| BOOLEAN| Да| True  
False  
`модерация`| Настройки модерации. При значении “true” включаются подпараметры `visual_input_moderation` и `visual_output_moderation`, оба по умолчанию имеют значение False.| DYNAMIC_COMBO| Да| ”false"  
"true”  
  
Примечания:

  * Когда для `moderation` установлено значение “true”, становятся доступны подпараметры `visual_input_moderation` и `visual_output_moderation`, оба по умолчанию имеют значение False. Они управляют модерацией входного изображения и содержимого выходного изображения.
  * Узел ограничивает максимальную сторону выходного изображения значением 8192 пикселя. Если выбранный множитель превышает это ограничение, а `auto_downscale` отключён, возникает ошибка. Включение `auto_downscale` позволяет узлу автоматически использовать меньший множитель или вместо этого уменьшить входное изображение.
  * Перед увеличением разрешения Bria сначала увеличивает короткую сторону входного изображения как минимум до 224 пикселей. Слишком вытянутые изображения могут вызвать ошибку с предложением обрезать их до более квадратной формы.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Изображение с увеличенным разрешением, возвращённое сервисом Bria.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaIncreaseResolution/ru.md)

* * *

**Source fingerprint (SHA-256):** `6db9bf6c0d8a79903893b352658d3a8e02f67d375f3d604e9ab2a69624142885`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaIncreaseResolution.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaIncreaseResolution)

[Bria FIBO 2.0 Image Edit](https://docs.comfy.org/ru/built-in-nodes/BriaImageEditNode)[Bria: изменить освещение](https://docs.comfy.org/ru/built-in-nodes/BriaRelight)
