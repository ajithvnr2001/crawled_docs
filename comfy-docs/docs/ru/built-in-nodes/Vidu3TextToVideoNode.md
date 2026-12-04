---
url: https://docs.comfy.org/ru/built-in-nodes/Vidu3TextToVideoNode/
title: Vidu Q3: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u0442\u0435\u043a\u0441\u0442\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.152060+00:00
---

# Vidu Q3: генерация видео по тексту - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Vidu3TextToVideoNode/

Vidu

# Vidu Q3: генерация видео по тексту - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Q3 Text-to-Video Generation создает видео на основе текстового описания.

Копировать страницуКопировать страницу

Узел Vidu Q3 Text-to-Video Generation создает видео на основе текстового описания. Он использует модель Vidu Q3 Pro или Q3 Turbo для генерации видеоконтента по вашему запросу, позволяя управлять длительностью видео, его разрешением, соотношением сторон и наличием аудиодорожки.

## Входы

### Общие входные параметры

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`model`| Модель, используемая для генерации видео. Выбор модели открывает дополнительные параметры конфигурации: соотношение сторон, разрешение, длительность и аудио.| DYNAMIC_COMBO| Да| `"viduq3-pro"`  
`"viduq3-turbo"`  
`prompt`| Текстовое описание для генерации видео, максимальная длина — 2000 символов.| STRING| Да| N/A  
`seed`| Значение seed для управления случайностью генерации (по умолчанию: 1).| INT| Да| от 0 до 2147483647  
  
### Входы viduq3-pro и viduq3-turbo

Следующие параметры конфигурации являются общими для моделей `viduq3-pro` и `viduq3-turbo`.

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`aspect_ratio`| Соотношение сторон выходного видео.| COMBO| Да| `"16:9"`  
`"9:16"`  
`"3:4"`  
`"4:3"`  
`"1:1"`  
`resolution`| Разрешение выходного видео.| COMBO| Да| `"720p"`  
`"1080p"`  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5).| INT| Да| от 1 до 16  
`audio`| Если включено, выводит видео со звуком (включая диалоги и звуковые эффекты) (по умолчанию: False).| BOOLEAN| Да| True/False  
  
**Примечание:** Параметры `aspect_ratio`, `resolution`, `duration` и `audio` обязательны после выбора `model`, так как являются частью его конфигурации. Поле `prompt` не должно быть пустым и не может превышать 2000 символов.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu3TextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `89c23454375a43cdfaf46c9e0e55a8a8166d02ada47ca2e237bd9f73fa4d78db`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Vidu3TextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Vidu3TextToVideoNode)

[Vidu Q3 Генерация видео по начальному и конечному кадрам](https://docs.comfy.org/ru/built-in-nodes/Vidu3StartEndToVideoNode)[Генерация видео из изображения Vidu Q4](https://docs.comfy.org/ru/built-in-nodes/Vidu4ImageToVideoNode)
