---
url: https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelNode/
title: Hi3D: \u0422\u0435\u043a\u0441\u0442\u0443\u0440\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:30.856981+00:00
---

# Hi3D: Текстурирование модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelNode/

3d

# Hi3D: Текстурирование модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Раскрасьте существующую модель GLB по одному эталонному изображению с помощью Hi3D.

Копировать страницуКопировать страницу

Раскрасьте существующую модель GLB по одному эталонному изображению с помощью Hi3D. Геометрия сохраняется, меняется только поверхность, поэтому скан или глиняная модель получает новую текстуру без ремешинга.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`model_3d`| Любая модель GLB, с текстурой или без. Геометрия сохраняется.| FILE3D| Да| GLB  
`изображение`| Эталонное изображение, задающее новые цвета.| IMAGE| Да| Одно изображение  
`модель`| Уровень качества текстуры. `"Flash"` создаёт текстуру 4096 px, `"Quality"` — 8192 px (по умолчанию: `"Quality"`).| COMBO| Да| `"Flash"`  
`"Quality"`  
`pbr`| Добавить карту металличности-шероховатости (по умолчанию: True).| BOOLEAN| Да| True или False  
`seed`| Сид, определяющий, будет ли узел запущен повторно; результаты недетерминированы независимо от сида (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** На вход должен подаваться файл GLB. Узел проверяет формат перед загрузкой и отклоняет все остальные.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GLB`| Модель с новой текстурой в формате GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `50dad7242d6389d6dc99b4fbbb1ec3d750efb3d6d71a279ebe3ea9f7e3fa0cc3`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hi3DTextureModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hi3DTextureModelNode)

[Hi3D: Текстурировать модель (несколько видов)](https://docs.comfy.org/ru/built-in-nodes/Hi3DTextureModelMultiViewNode)[ByteDance Seed Audio 1.0](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio)
