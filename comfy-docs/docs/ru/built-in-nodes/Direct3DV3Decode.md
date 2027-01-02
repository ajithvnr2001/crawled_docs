---
url: https://docs.comfy.org/ru/built-in-nodes/Direct3DV3Decode/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:20.944373+00:00
---

# Декодирование Direct3D-V3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Direct3DV3Decode/

Direct3d V3

# Декодирование Direct3D-V3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Direct3D-V3 Decode извлекает поверхность сэмплированного SDF с помощью Surface Nets в системе координат входного меша.

Копировать страницуКопировать страницу

Узел Direct3D-V3 Decode извлекает поверхность сэмплированного SDF с помощью Surface Nets в системе координат входного меша. Он преобразует латент, полученный на шаге сэмплирования Direct3D-V3, обратно в меш.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`сэмплы`| Строки латента сэмплированного SDF для декодирования. Каждая строка размещается в системе координат меша, из которого она получена.| LATENT| Да| N/A  
  
**Примечание:** Если батч содержит одну строку латента, выходом является один меш; несколько строк упаковываются в переменный батч мешей.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`сетка`| Извлечённый поверхностный меш.| MESH  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3Decode/ru.md)

* * *

**Source fingerprint (SHA-256):** `223113801987132073fcccecf5e5f90bd005c205508cd20283a253313c895c49`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Direct3DV3Decode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Direct3DV3Decode)

[Пустое latent-аудио ACE Music Flash](https://docs.comfy.org/ru/built-in-nodes/EmptyAceMusicFlashLatentAudio)[Аудиоэнкодер - Загрузчик](https://docs.comfy.org/ru/built-in-nodes/AudioEncoderLoader)
