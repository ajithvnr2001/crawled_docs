---
url: https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframeNode/
title: Luma Ray 3.2 \u041a\u043b\u044e\u0447\u0435\u0432\u043e\u0439 \u043a\u0430\u0434\u0440 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.692583+00:00
---

# Luma Ray 3.2 Ключевой кадр - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframeNode/

Luma

# Luma Ray 3.2 Ключевой кадр - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел привязывает направляющее изображение к определённой позиции на временной шкале выходного видео Luma Ray 3.2.

Копировать страницуКопировать страницу

Этот узел привязывает направляющее изображение к определённой позиции на временной шкале выходного видео Luma Ray 3.2. Подключите этот узел ко входу “keyframes” узла Luma Ray 3.2 Keyframes to Video и объединяйте несколько ключевых кадров в цепочку, подключая необязательный вход “keyframes”.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Направляющее изображение, размещаемое в выбранный момент выходного видео.| IMAGE| Да| -  
`position`| Способ размещения этого изображения на временной шкале выходного видео.| DYNAMIC_COMBO| Да| ”Fraction of duration (0.0-1.0)"  
"Absolute time (seconds)“  
`keyframes`| Необязательные более ранние ключевые кадры для объединения в цепочку с текущим.| LUMA_RAY32_KEYFRAME| Нет| -  
  
### Входы Fraction of duration (0.0-1.0)

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`fraction`| Где в выходном видео применяется это изображение (0.0 = начало, 1.0 = конец). По умолчанию: 0.0.| FLOAT| Да| 0.0 до 1.0 (шаг: 0.01)  
  
### Входы Absolute time (seconds)

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`seconds`| Время в секундах от начала выходного видео, в которое применяется это изображение. По умолчанию: 0.0.| FLOAT| Да| 0.0 до 10.0 (шаг: 0.1)  
  
Параметр `position` определяет, какое значение используется для размещения изображения на временной шкале. Отображается и используется только подпараметр, относящийся к выбранной опции: `fraction` для “Fraction of duration (0.0-1.0)” и `seconds` для “Absolute time (seconds)”.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`keyframes`| Цепочка ключевых кадров, которая включает новый ключевой кадр вместе с любыми необязательными более ранними ключевыми кадрами.| LUMA_RAY32_KEYFRAME  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32KeyframeNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b49d879888e6e83d6937068e799ea583ed5c90284e829ac496821eea330fe9c7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaRay32KeyframeNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaRay32KeyframeNode)

[Luma Ray 3.2 Изображение в видео](https://docs.comfy.org/ru/built-in-nodes/LumaRay32ImageToVideoNode)[Luma Ray 3.2: Ключевые кадры в видео](https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframesToVideoNode)
