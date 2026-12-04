---
url: https://docs.comfy.org/ru/built-in-nodes/Krea2StyleReferenceNode/
title: Krea 2 Style Reference - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:32.415665+00:00
---

# Krea 2 Style Reference - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Krea2StyleReferenceNode/

Krea

# Krea 2 Style Reference - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Krea 2 Style Reference позволяет добавить референсное изображение для влияния на стиль генерации изображений Krea 2.

Копировать страницуКопировать страницу

## Обзор

Узел Krea 2 Style Reference позволяет добавить референсное изображение для влияния на стиль генерации изображений Krea 2. Вы можете объединять несколько стилевых референсов в цепочку (до 10 штук) и передавать объединённый результат в узел Krea 2 Image. Каждое предоставленное изображение загружается в хранилище ComfyAPI и передаётся в виде URL-адреса.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Референсное изображение, стиль которого влияет на генерацию.| IMAGE| Да| -  
`strength`| Сила влияния референса (по умолчанию: 1.0).| FLOAT| Да| от 0.0 до 1.0 (шаг: 0.05)  
`style_reference`| Опциональная входящая цепочка стилевых референсов; данный узел добавляет ещё один элемент.| STYLE_REF| Нет| -  
  
**Примечание об ограничениях:** В общей сложности можно объединить не более 10 стилевых референсов в цепочку. При попытке добавить 11-й референс узел выдаст ошибку.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`style_reference`| Список записей стилевых референсов, каждая из которых содержит URL-адрес и значение силы влияния. Передайте этот выход в узел Krea 2 Image.| STYLE_REF  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Krea2StyleReferenceNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6f68e5eea264e77beed4f9c5f4c8830fce7c25dfac813ffbf1951eafbb7edf72`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Krea2StyleReferenceNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Krea2StyleReferenceNode)

[Krea 2 Image](https://docs.comfy.org/ru/built-in-nodes/Krea2ImageNode)[Krea 3: изображение](https://docs.comfy.org/ru/built-in-nodes/Krea3ImageNode)
