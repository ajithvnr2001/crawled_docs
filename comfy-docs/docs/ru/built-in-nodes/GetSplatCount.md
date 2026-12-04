---
url: https://docs.comfy.org/ru/built-in-nodes/GetSplatCount/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u043a\u043e\u043b\u0438\u0447\u0435\u0441\u0442\u0432\u043e \u0441\u043f\u043b\u0430\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:25.031033+00:00
---

# Получить количество сплатов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetSplatCount/

Splat

# Получить количество сплатов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел “Получить количество сплэтов” возвращает общее количество сплэтов (гауссовых точек) в пакете сплэтов, суммированное по всем элементам пакета.

Копировать страницуКопировать страницу

Узел “Получить количество сплэтов” возвращает общее количество сплэтов (гауссовых точек) в пакете сплэтов, суммированное по всем элементам пакета. Он передает исходные данные сплэтов без изменений, предоставляя при этом подсчет количества содержащихся в них отдельных сплэтов.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`splat`| Данные сплэтов для подсчета количества сплэтов| SPLAT| Да| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`splat`| Исходные данные сплэтов, переданные без изменений| SPLAT  
`count`| Общее количество сплэтов, суммированное по пакету| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetSplatCount/ru.md)

* * *

**Source fingerprint (SHA-256):** `fbb913b70bbbe4701b91783b6f47969d9132737c464ae590243f9f38061a05dc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetSplatCount.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetSplatCount)

[Получить Splat](https://docs.comfy.org/ru/built-in-nodes/File3DToSplat)[Объединить сплаты](https://docs.comfy.org/ru/built-in-nodes/MergeSplat)
