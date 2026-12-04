---
url: https://docs.comfy.org/ru/built-in-nodes/FluxEraseNode/
title: Flux \u0423\u0434\u0430\u043b\u0438\u0442\u044c \u043e\u0431\u044a\u0435\u043a\u0442 \u0441 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:21.960691+00:00
---

# Flux Удалить объект с изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxEraseNode/

BFL

# Flux Удалить объект с изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Удаляет объект под маской из изображения и восстанавливает фон.

Копировать страницуКопировать страницу

Удаляет объект под маской из изображения и восстанавливает фон. Закрасьте маской то, что нужно стереть, и узел заполнит область правдоподобным содержимым фона.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Входное изображение для обработки| IMAGE| Да| -  
`mask`| Белые области удаляются; черные области сохраняются| MASK| Да| -  
`dilate_pixels`| Расширяет границы маски для обеспечения чистого покрытия краев объекта (по умолчанию: 10)| INT| Да| 0 до 25  
`seed`| Случайное зерно (seed), используемое для создания шума (по умолчанию: 0)| INT| Нет| 0 до 2147483647  
  
**Примечание:** Входное изображение должно быть не менее 256x256 пикселей по обоим измерениям. Маска автоматически изменяется в соответствии с размером изображения, а альфа-канал изображения удаляется перед обработкой.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Результирующее изображение с удаленным объектом под маской и восстановленным фоном| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxEraseNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `124be59b9829aa9f865d7ec76cd68f7978e2010cd3a84f25742a1c17f2d70b76`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxEraseNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxEraseNode)

[FLUX 3 Image](https://docs.comfy.org/ru/built-in-nodes/Flux3ImageNode)[Flux.1 Расширить изображение](https://docs.comfy.org/ru/built-in-nodes/FluxProExpandNode)
