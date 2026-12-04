---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3DigitalIllustration/
title: Recraft \u0421\u0442\u0438\u043b\u044c - \u0426\u0438\u0444\u0440\u043e\u0432\u0430\u044f \u0438\u043b\u043b\u044e\u0441\u0442\u0440\u0430\u0446\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.384989+00:00
---

# Recraft Стиль - Цифровая иллюстрация - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3DigitalIllustration/

Recraft

# Recraft Стиль - Цифровая иллюстрация - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел настраивает стиль для использования с Recraft API, в частности выбирая стиль “digitalillustration”.

Копировать страницуКопировать страницу

Этот узел настраивает стиль для использования с Recraft API, в частности выбирая стиль “digital_illustration”. Он позволяет выбрать необязательный подстиль для дальнейшего уточнения художественного направления генерируемого изображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`подстиль`| Необязательный подстиль для указания конкретного типа цифровой иллюстрации. Если не выбран, используется базовый стиль “digital_illustration”.| STRING| Нет| `"digital_illustration"`  
`"digital_illustration_anime"`  
`"digital_illustration_cartoon"`  
`"digital_illustration_comic"`  
`"digital_illustration_concept_art"`  
`"digital_illustration_fantasy"`  
`"digital_illustration_futuristic"`  
`"digital_illustration_graffiti"`  
`"digital_illustration_graphic_novel"`  
`"digital_illustration_hyperrealistic"`  
`"digital_illustration_ink"`  
`"digital_illustration_manga"`  
`"digital_illustration_minimalist"`  
`"digital_illustration_pixel_art"`  
`"digital_illustration_pop_art"`  
`"digital_illustration_retro"`  
`"digital_illustration_sci_fi"`  
`"digital_illustration_sticker"`  
`"digital_illustration_street_art"`  
`"digital_illustration_surreal"`  
`"digital_illustration_vector"`  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`recraft_style`| Сконфигурированный объект стиля, содержащий выбранный стиль “digital_illustration” и необязательный подстиль, готовый для передачи другим узлам Recraft API.| STYLEV3  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3DigitalIllustration/ru.md)

* * *

**Source fingerprint (SHA-256):** `e52790a670839608ee1cb576e802a54d3bf2ca879ec288a24acd4ac7db27021a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftStyleV3DigitalIllustration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftStyleV3DigitalIllustration)

[Recraft Замена Фона](https://docs.comfy.org/ru/built-in-nodes/RecraftReplaceBackgroundNode)[Recraft Style - Infinite Style Library](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)
