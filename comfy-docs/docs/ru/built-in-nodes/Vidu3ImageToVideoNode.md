---
url: https://docs.comfy.org/ru/built-in-nodes/Vidu3ImageToVideoNode/
title: Vidu Q3: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0438\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.016727+00:00
---

# Vidu Q3: генерация видео из изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Vidu3ImageToVideoNode/

Vidu

# Vidu Q3: генерация видео из изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Q3 Image-to-Video Generation создаёт видеопоследовательность, начиная с входного изображения.

Копировать страницуКопировать страницу

Узел Vidu Q3 Image-to-Video Generation создаёт видеопоследовательность, начиная с входного изображения. Он использует модель Vidu Q3 для анимации изображения, при необходимости с управлением через текстовую подсказку, и выводит видеофайл.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, используемая для генерации видео.| DYNAMIC_COMBO| Да| `"viduq3-pro"`  
`"viduq3-turbo"`  
`image`| Изображение, используемое в качестве начального кадра генерируемого видео.| IMAGE| Да| -  
`prompt`| Необязательная текстовая подсказка для генерации видео (максимум 2000 символов) (по умолчанию: пустая).| STRING| Да| -  
`seed`| Значение seed, используемое для управления случайностью генерации (по умолчанию: 1).| INT| Да| от 0 до 2147483647  
  
### Входы viduq3-pro

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`resolution`| Разрешение выходного видео.| COMBO| Да| `"720p"`  
`"1080p"`  
`"2K"`  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5).| INT| Да| от 1 до 16  
`audio`| Если включено, выводит видео со звуком (включая диалоги и звуковые эффекты) (по умолчанию: False).| BOOLEAN| Да| `True`  
`False`  
  
### Входы viduq3-turbo

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`resolution`| Разрешение выходного видео.| COMBO| Да| `"720p"`  
`"1080p"`  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5).| INT| Да| от 1 до 16  
`audio`| Если включено, выводит видео со звуком (включая диалоги и звуковые эффекты) (по умолчанию: False).| BOOLEAN| Да| `True`  
`False`  
  
**Примечание:** Соотношение сторон `image` должно быть от 1:4 до 4:1 (от портретной до альбомной ориентации). `prompt` необязателен, но не может превышать 2000 символов. Доступные варианты `resolution` зависят от выбранной модели: `"viduq3-pro"` поддерживает `"720p"`, `"1080p"` и `"2K"`; `"viduq3-turbo"` поддерживает `"720p"` и `"1080p"`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu3ImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `77500d1e19928128decc010540670e311cd8ec4fcad913412517f47f0e27e15f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Vidu3ImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Vidu3ImageToVideoNode)

[Vidu2 Генерация видео по тексту](https://docs.comfy.org/ru/built-in-nodes/Vidu2TextToVideoNode)[Vidu Q3 Генерация видео по начальному и конечному кадрам](https://docs.comfy.org/ru/built-in-nodes/Vidu3StartEndToVideoNode)
