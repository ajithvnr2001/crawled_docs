---
url: https://docs.comfy.org/ru/built-in-nodes/Vidu4ImageToVideoNode/
title: \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0438\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f Vidu Q4 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.643128+00:00
---

# Генерация видео из изображения Vidu Q4 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Vidu4ImageToVideoNode/

Vidu

# Генерация видео из изображения Vidu Q4 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт видео из начального кадра и необязательного промпта с помощью модели Vidu Q4.

Копировать страницуКопировать страницу

Создаёт видео из начального кадра и необязательного промпта с помощью модели Vidu Q4. Выходное видео сохраняет соотношение сторон входного изображения. Выбор `model` открывает параметры, специфичные для этой модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Начальный кадр генерируемого видео. Соотношение сторон должно быть в диапазоне от 1:5 до 5:1.| IMAGE| Да| N/A  
`модель`| Модель, используемая для генерации видео. При выборе модели отображаются специфичные для неё параметры: `prompt`, `resolution`, `duration`, `audio` и `seed`.| DYNAMIC_COMBO| Да| `"Vidu Q4 Preview"`  
`prompt`| Необязательный текстовый промпт для генерации видео длиной до 5000 символов (по умолчанию: пусто).| STRING| Да| Любой текст  
`resolution`| Разрешение выходного видео (по умолчанию: `"720p"`).| COMBO| Да| `"540p"`  
`"720p"`  
`"1080p"`  
`"2K"`  
`"4K"`  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5).| INT| Да| от 3 до 16  
`audio`| Если включено, выводит видео со звуком, включая диалоги и звуковые эффекты (по умолчанию: True).| BOOLEAN| Да| `True`  
`False`  
`seed`| Seed управляет тем, должен ли узел перезапускаться; результаты недетерминированы независимо от seed. Этот параметр имеет функциональность «control after generate» (по умолчанию: 42).| INT| Да| от 1 до 2147483647  
  
**Примечание:** Соотношение сторон `image` должно оставаться в диапазоне от 1:5 до 5:1, а `prompt` не может превышать 5000 символов. Результат сохраняет соотношение сторон входного изображения, поэтому выходной размер соответствует настройке `resolution` только в пределах этого соотношения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu4ImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `8778696edbdfb821afaa99dcba09cbebff57fd4cd2378273e82ad9fb18600b62`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Vidu4ImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Vidu4ImageToVideoNode)

[Vidu Q3: генерация видео по тексту](https://docs.comfy.org/ru/built-in-nodes/Vidu3TextToVideoNode)[Генерация видео по референсам Vidu Q4](https://docs.comfy.org/ru/built-in-nodes/Vidu4ReferenceVideoNode)
