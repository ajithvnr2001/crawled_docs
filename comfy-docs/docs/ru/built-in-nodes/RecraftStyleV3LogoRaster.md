---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3LogoRaster/
title: Recraft Style - \u041b\u043e\u0433\u043e\u0442\u0438\u043f \u0420\u0430\u0441\u0442\u0440 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.590291+00:00
---

# Recraft Style - Логотип Растр - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3LogoRaster/

Recraft

# Recraft Style - Логотип Растр - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел выбирает растровый стиль логотипа и конкретный подстиль для генерации изображений логотипов.

Копировать страницуКопировать страницу

Этот узел выбирает растровый стиль логотипа и конкретный подстиль для генерации изображений логотипов. Он специализируется на создании дизайнов логотипов с визуальными решениями на основе растровой графики. Выбранный стиль возвращается как настройка стиля Recraft, которую можно передать другим узлам Recraft.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`подстиль`| Конкретный подстиль растрового логотипа, применяемый для генерации логотипа| COMBO| Да| `"bold"`  
`"minimal"`  
`"vibrant"`  
`"handdrawn"`  
`"geometric"`  
`"vintage"`  
`"neon"`  
`"gradient"`  
`"flat"`  
`"outline"`  
`"mascot"`  
`"badge"`  
`"abstract"`  
`"retro"`  
`"modern"`  
`"playful"`  
`"luxury"`  
`"tech"`  
`"nature"`  
`"food"`  
`"sport"`  
`"fashion"`  
`"music"`  
`"travel"`  
`"education"`  
`"health"`  
`"finance"`  
`"realestate"`  
`"nonprofit"`  
  
Примечание: Подстиль должен быть выбран всегда; варианта «none» не существует.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`recraft_style`| Выбранная конфигурация стиля Recraft, включающая растровый стиль логотипа и выбранный подстиль| CUSTOM  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3LogoRaster/ru.md)

* * *

**Source fingerprint (SHA-256):** `59c3af980261d2b20b6d401980639c6bbc3a8b7c4e2370ca048ccb07535b10e7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftStyleV3LogoRaster.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftStyleV3LogoRaster)

[Recraft Style - Infinite Style Library](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)[Recraft Style - Реалистичное изображение](https://docs.comfy.org/ru/built-in-nodes/RecraftStyleV3RealisticImage)
