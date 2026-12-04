---
url: https://docs.comfy.org/ru/built-in-nodes/Trellis2Conditioning/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:13.649857+00:00
---

# Кондиционирование Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Trellis2Conditioning/

Trellis

# Кондиционирование Trellis2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Trellis2Conditioning преобразует входное изображение в данные кондиционирования для модели TRELLIS.2.

Копировать страницуКопировать страницу

Trellis2Conditioning преобразует входное изображение в данные кондиционирования для модели TRELLIS.2. Он использует модель CLIP vision для кодирования изображения в два набора признаков (в масштабах 512 и 1024) и упаковывает их в положительную пару кондиционирования, а также создаёт соответствующую отрицательную пару кондиционирования, заполненную нулями, которая служит пустым эталоном.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip_vision_model`| Модель CLIP vision, используемая для кодирования изображения в признаки кондиционирования.| CLIP_VISION| Да| Любая доступная модель CLIP vision  
`изображение`| Предварительно обработанное изображение из ImageCropToMask (pad_factor=1.0 для TRELLIS.2).| IMAGE| Да| Любое изображение  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`позитивное`| Кондиционирование, содержащее закодированные признаки изображения в масштабах 512 и 1024, используемое в качестве положительного кондиционирования для модели TRELLIS.2.| CONDITIONING  
`негативное`| Кондиционирование, заполненное нулями, имеющее ту же форму, что и положительное кондиционирование, и используемое в качестве пустого отрицательного эталона.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Trellis2Conditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `467698e58558ceca9ac633d63aacf360a1eb674ac4ebd47de7423f85e62c0fe6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Trellis2Conditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Trellis2Conditioning)

[Pixal3D многовидовое кондиционирование](https://docs.comfy.org/ru/built-in-nodes/Pixal3DMultiViewConditioning)[Этап формы Trellis2](https://docs.comfy.org/ru/built-in-nodes/Trellis2ShapeStage)
