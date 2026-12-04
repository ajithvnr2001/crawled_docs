---
url: https://docs.comfy.org/ru/built-in-nodes/ViduImageToVideoNode/
title: Vidu Image To Video Generation - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:20.423180+00:00
---

# Vidu Image To Video Generation - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ViduImageToVideoNode/

Vidu

# Vidu Image To Video Generation - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Vidu Image To Video Generation создает короткое видео из начального изображения и необязательного текстового описания.

Копировать страницуКопировать страницу

Узел Vidu Image To Video Generation создает короткое видео из начального изображения и необязательного текстового описания. Он использует модель ИИ для генерации видеоконтента, продолжающегося от предоставленного кадра изображения, и возвращает результирующее видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Название модели (по умолчанию: viduq1)| COMBO| Да| `viduq1`  
`image`| Изображение, используемое в качестве начального кадра генерируемого видео| IMAGE| Да| -  
`prompt`| Текстовое описание для генерации видео (по умолчанию: пусто)| STRING| Нет| -  
`duration`| Длительность выходного видео в секундах (по умолчанию: 5, фиксированное значение 5 секунд)| INT| Нет| 5-5  
`seed`| Зерно для генерации видео (0 для случайного) (по умолчанию: 0)| INT| Нет| 0-2147483647  
`resolution`| Поддерживаемые значения могут различаться в зависимости от модели и длительности (по умолчанию: 1080p)| COMBO| Нет| `1080p`  
`movement_amplitude`| Амплитуда движения объектов в кадре (по умолчанию: auto)| COMBO| Нет| `auto`  
`small`  
`medium`  
`large`  
  
**Ограничения:**

  * Допускается только одно входное изображение (обработка нескольких изображений невозможна).
  * Входное изображение должно иметь соотношение сторон от 1:4 до 4:1.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное выходное видео| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduImageToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `064b3efba8219770595e68a6607a6f8113d1be7c9f3863a4740ee5c3a146d91e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ViduImageToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ViduImageToVideoNode)

[Vidu: расширение видео](https://docs.comfy.org/ru/built-in-nodes/ViduExtendVideoNode)[Vidu: генерация видео с несколькими ключевыми кадрами](https://docs.comfy.org/ru/built-in-nodes/ViduMultiFrameVideoNode)
