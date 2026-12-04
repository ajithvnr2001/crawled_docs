---
url: https://docs.comfy.org/ru/built-in-nodes/StringCompare/
title: \u0421\u0440\u0430\u0432\u043d\u0438\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:09.263292+00:00
---

# Сравнить - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StringCompare/

Text

# Сравнить - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StringCompare сравнивает две текстовые строки, используя различные методы сравнения.

Копировать страницуКопировать страницу

Узел StringCompare сравнивает две текстовые строки, используя различные методы сравнения. Он может проверять, начинается ли одна строка с другой, заканчивается ли другой, или являются ли обе строки полностью равными. Сравнение может выполняться с учётом или без учёта регистра символов.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка_a`| Первая строка для сравнения| STRING| Да| -  
`строка_b`| Вторая строка для сравнения| STRING| Да| -  
`режим`| Метод сравнения (по умолчанию: “Starts With”)| COMBO| Да| ”Starts With"  
"Ends With"  
"Equal”  
`с_учетом_регистра`| Учитывать ли регистр символов при сравнении (по умолчанию: true)| BOOLEAN| Нет| -  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Возвращает true, если условие сравнения выполнено, и false в противном случае| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StringCompare/ru.md)

* * *

**Source fingerprint (SHA-256):** `4491e4acd2c1881e9c924c6ae51d764dec5f46279094d173fe551e9ee9256597`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StringCompare.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StringCompare)

[Сохранить текст](https://docs.comfy.org/ru/built-in-nodes/SaveText)[Объединить](https://docs.comfy.org/ru/built-in-nodes/StringConcatenate)
