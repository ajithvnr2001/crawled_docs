---
url: https://docs.comfy.org/ru/built-in-nodes/SetUnionControlNetType/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0442\u0438\u043f \u043e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u043d\u043e\u0433\u043e ControlNet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.599265+00:00
---

# Установить тип объединенного ControlNet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SetUnionControlNetType/

Controlnet

# Установить тип объединенного ControlNet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SetUnionControlNetType позволяет выбрать, какой тип управления использует ControlNet.

Копировать страницуКопировать страницу

Узел SetUnionControlNetType позволяет выбрать, какой тип управления использует ControlNet. Он принимает существующий ControlNet и создаёт изменённую копию с выбранным типом управления, оставляя исходный ControlNet без изменений. Когда выбрано “auto”, сохранённый тип управления очищается, чтобы тип можно было определить автоматически.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`control_net`| ControlNet для изменения с новой настройкой типа| CONTROL_NET| Да| -  
`тип`| Тип ControlNet для применения. Используйте “auto” для автоматического определения типа или выберите конкретный тип ControlNet из доступных вариантов (по умолчанию: “auto”)| COMBO| Да| `"auto"`  
`"openpose"`  
`"depth"`  
`"hed/pidi/softedge"`  
`"canny"`  
`"scribble"`  
`"seg"`  
`"tile"`  
`"inpaint"`  
`"lineart"`  
`"blur"`  
`"mlsd"`  
`"normalbae"`  
`"mask"`  
  
Когда для `type` установлено `"auto"`, узел очищает сохранённый тип управления, чтобы тип можно было определить автоматически. Когда выбран конкретный тип, узел сохраняет соответствующий тип управления в скопированном ControlNet. Входной ControlNet никогда не изменяется на месте; вместо этого возвращается изменённая копия.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`control_net`| Изменённый ControlNet с применённой указанной настройкой типа| CONTROL_NET  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetUnionControlNetType/ru.md)

* * *

**Source fingerprint (SHA-256):** `db4b1a3cebafcff2be3172faa09cecbd5e19331376491c491cbe359013ed3da3`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SetUnionControlNetType.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SetUnionControlNetType)

[Применить ControlNet для инпейнтинга AliMama](https://docs.comfy.org/ru/built-in-nodes/ControlNetInpaintingAliMamaApply)[CosmosImageToVideoLatent](https://docs.comfy.org/ru/built-in-nodes/CosmosImageToVideoLatent)
