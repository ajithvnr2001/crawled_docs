---
url: https://docs.comfy.org/ru/built-in-nodes/StringContains/
title: \u0421\u043e\u0434\u0435\u0440\u0436\u0438\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:09.636751+00:00
---

# Содержит - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StringContains/

Text

# Содержит - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StringContains проверяет, содержит ли заданная строка указанную подстроку.

Копировать страницуКопировать страницу

Узел StringContains проверяет, содержит ли заданная строка указанную подстроку. Проверка может выполняться с учетом или без учета регистра символов, возвращая логический результат, указывающий, была ли найдена подстрока в основной строке.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка`| Основная текстовая строка, в которой выполняется поиск| STRING| Да| -  
`подстрока`| Текст для поиска в основной строке| STRING| Да| -  
`с_учетом_регистра`| Определяет, следует ли учитывать регистр символов при поиске (по умолчанию: true)| BOOLEAN| Нет| -  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`contains`| Возвращает true, если подстрока найдена в строке, и false в противном случае| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StringContains/ru.md)

* * *

**Source fingerprint (SHA-256):** `ef7329ca8586e0f894306d93835490edb948a346db1e0cb011e4da5a6fe44202`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StringContains.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StringContains)

[Объединить](https://docs.comfy.org/ru/built-in-nodes/StringConcatenate)[Форматировать текст](https://docs.comfy.org/ru/built-in-nodes/StringFormat)
