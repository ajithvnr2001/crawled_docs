---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftColorRGB/
title: Recraft Color RGB - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:52.385414+00:00
---

# Recraft Color RGB - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftColorRGB/

Recraft

# Recraft Color RGB - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт цвет Recraft, задавая отдельные значения красного, зелёного и синего.

Копировать страницуКопировать страницу

Создаёт цвет Recraft, задавая отдельные значения красного, зелёного и синего. Этот узел принимает целочисленные значения RGB (0–255) и преобразует их в формат цвета Recraft, который можно использовать в других операциях Recraft. Вы также можете опционально предоставить существующую цепочку цветов Recraft, чтобы расширить её новым цветом.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`r`| Значение красного компонента цвета (по умолчанию: 0)| INT| Да| 0–255  
`g`| Значение зелёного компонента цвета (по умолчанию: 0)| INT| Да| 0–255  
`b`| Значение синего компонента цвета (по умолчанию: 0)| INT| Да| 0–255  
`recraft_color`| Опциональная существующая цепочка цветов Recraft для расширения новым цветом RGB| COLOR| Нет| —  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`recraft_color`| Созданный объект цвета Recraft, содержащий указанные значения RGB, или расширенная цепочка цветов, если была предоставлена существующая| COLOR  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftColorRGB/ru.md)

* * *

**Source fingerprint (SHA-256):** `8c3503632d085fa4c1771f92f17008b7b051e9604d9e7d1e7d352cbbbd22dddc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftColorRGB.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftColorRGB)

[Qwen Image 3 Text to Image](https://docs.comfy.org/ru/built-in-nodes/QwenImageTextToImageApi)[Recraft Controls](https://docs.comfy.org/ru/built-in-nodes/RecraftControls)
