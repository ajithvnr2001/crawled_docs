---
url: https://docs.comfy.org/ru/built-in-nodes/MagnificImageStyleTransferNode/
title: Magnific \u041f\u0435\u0440\u0435\u043d\u043e\u0441 \u0441\u0442\u0438\u043b\u044f \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.419867+00:00
---

# Magnific Перенос стиля изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MagnificImageStyleTransferNode/

Magnific

# Magnific Перенос стиля изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет визуальный стиль из эталонного изображения к вашему входному изображению.

Копировать страницуКопировать страницу

Этот узел применяет визуальный стиль из эталонного изображения к вашему входному изображению. Он использует внешний AI-сервис для обработки изображений, позволяя вам контролировать силу переноса стиля и сохранение структуры исходного изображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение, к которому применяется перенос стиля.| IMAGE| Да| -  
`reference_image`| Эталонное изображение для извлечения стиля.| IMAGE| Да| -  
`prompt`| Необязательный текстовый запрос для управления переносом стиля.| STRING| Нет| -  
`style_strength`| Процент силы стиля (по умолчанию: 100).| INT| Нет| от 0 до 100  
`structure_strength`| Сохраняет структуру исходного изображения (по умолчанию: 50).| INT| Нет| от 0 до 100  
`flavor`| Вариант переноса стиля.| COMBO| Нет| ”faithful"  
"gen_z"  
"psychedelia"  
"detaily"  
"clear"  
"donotstyle"  
"donotstyle_sharp”  
`engine`| Выбор обрабатывающего движка.| COMBO| Нет| ”balanced"  
"definio"  
"illusio"  
"3d_cartoon"  
"colorful_anime"  
"caricature"  
"real"  
"super_real"  
"softy”  
`portrait_mode`| Включить портретный режим для улучшения черт лица.| COMBO| Нет| ”disabled"  
"enabled”  
`portrait_style`| Визуальный стиль, применяемый к портретным изображениям. Этот параметр доступен только когда `portrait_mode` установлен в “enabled”.| COMBO| Нет| ”standard"  
"pop"  
"super_pop”  
`portrait_beautifier`| Интенсивность улучшения черт лица на портретах. Этот параметр доступен только когда `portrait_mode` установлен в “enabled”.| COMBO| Нет| ”none"  
"beautify_face"  
"beautify_face_max”  
`fixed_generation`| Если отключено, каждое создание будет вносить элемент случайности, что приведет к более разнообразным результатам (по умолчанию: True).| BOOLEAN| Нет| -  
  
**Ограничения:**

  * Требуется ровно одно `image` и одно `reference_image`.
  * Оба изображения должны иметь соотношение сторон от 1:3 до 3:1.
  * Минимальная высота и ширина обоих изображений должна составлять 160 пикселей.
  * Параметры `portrait_style` и `portrait_beautifier` активны и обязательны только когда `portrait_mode` установлен в “enabled”.



## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Результирующее изображение после применения переноса стиля.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MagnificImageStyleTransferNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `4ae400183618953c369d089d39b878f0a24592967c29d779c577fb8b7339dea8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MagnificImageStyleTransferNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MagnificImageStyleTransferNode)

[Magnific: Улучшение кожи на изображении](https://docs.comfy.org/ru/built-in-nodes/MagnificImageSkinEnhancerNode)[Magnific Image Upscale (Creative)](https://docs.comfy.org/ru/built-in-nodes/MagnificImageUpscalerCreativeNode)
