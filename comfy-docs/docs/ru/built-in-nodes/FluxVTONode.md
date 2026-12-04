---
url: https://docs.comfy.org/ru/built-in-nodes/FluxVTONode/
title: Flux \u0412\u0438\u0440\u0442\u0443\u0430\u043b\u044c\u043d\u0430\u044f \u043f\u0440\u0438\u043c\u0435\u0440\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.330571+00:00
---

# Flux Виртуальная примерка - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxVTONode/

BFL

# Flux Виртуальная примерка - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел выполняет виртуальную примерку, надевая на человека одежду из предоставленного изображения.

Копировать страницуКопировать страницу

Этот узел выполняет виртуальную примерку, надевая на человека одежду из предоставленного изображения. Он отправляет изображения человека и одежды в сервис BFL Flux VTO, который генерирует реалистичное изображение человека, носящего эту одежду. Необязательная текстовая инструкция может описывать, как одежда должна сидеть или выглядеть.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`person`| Изображение человека, на которого нужно надеть одежду.| IMAGE| Да| -  
`garment`| Изображение одежды, которую нужно применить.| IMAGE| Да| -  
`prompt`| Необязательная инструкция по стилю на естественном языке (например, как одежда должна сидеть). По умолчанию — пустая строка.| STRING| Нет| -  
`seed`| Случайное зерно, используемое для создания шума. По умолчанию: 0.| INT| Нет| от 0 до 18446744073709551615  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Результирующее изображение, показывающее человека в предоставленной одежде.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxVTONode/ru.md)

* * *

**Source fingerprint (SHA-256):** `5e0777dedcbd6275e31a16f6f5d78f4166147266c0c88531c5843a027702e594`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxVTONode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxVTONode)

[Flux 1.1 [pro] Ultra Image](https://docs.comfy.org/ru/built-in-nodes/FluxProUltraImageNode)[Bria: добавить объект](https://docs.comfy.org/ru/built-in-nodes/BriaAddObject)
